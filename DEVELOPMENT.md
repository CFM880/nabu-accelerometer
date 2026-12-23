# Nabu accelerometer final implementation

## Hardware ownership

Nabu 的 LSM6DSO 位于 SSC serial engine 2，由 SLPI 固件拥有。最终实现不创建 AP-side
SCC clock provider，也不让 `spi-geni-qcom` 访问 SSC MMIO。

设备树只启用已有的 `remoteproc_slpi`，指定 Nabu SLPI firmware，并给三个 FastRPC
compute context bank 标记 `dma-coherent`：

```dts
&remoteproc_slpi {
    firmware-name = "qcom/sm8150/xiaomi/nabu/slpi_nb.mbn";
    status = "okay";

    glink-edge {
        fastrpc {
            qcom,protection-domain = "tms/servreg", "msm/slpi/root_pd";
        };
    };
};
```

## FastRPC fixes

SM8150 SDSP 把 context-bank SID 放入 DSP 地址高位。补丁为 FastRPC DMA buffer 建立相应
的高 IOVA alias，并在释放 buffer 时撤销映射。

同一补丁为 SM8150 PD mapper 增加 `msm/slpi/root_pd` 和
`msm/slpi/sensor_pd`。FastRPC 订阅 root-PD 状态：

- PD 已为 `UP`：`FASTRPC_IOCTL_INIT_ATTACH_SNS` 立即继续；
- PD 尚未 `UP`：等待 PDR 通知；
- 15 秒仍无通知：返回 `-ETIMEDOUT`；
- SLPI 重启：状态回落并等待下一次 `UP`。

确认日志：

```text
enabling SM8150 SDSP high-IOVA workaround
tracking protection domain msm/slpi/root_pd for tms/servreg
protection domain msm/slpi/root_pd is up
```

## Userspace

`hexagonrpcd` 使用 `/dev/fastrpc-sdsp` 并把 `/lib/firmware/hexagonfs` 提供给 sensors
PD。libssc 0.4.4 通过 QRTR/QMI 读取 SSC 数据。iio-sensor-proxy 3.9 的 SSC backend
向桌面导出加速度计、环境光和罗盘，udev mount matrix 为：

```text
-1,0,0;0,-1,0;0,0,1
```

环境光来自 TCS3701，罗盘和加速度计方向都来自 Qualcomm Rotation Vector（5 Hz）。
LSM6DSO 原始加速度计为 26 Hz 连续流，每条上报都会唤醒 AP，仅方向就约 1.5% CPU，
因此 `patches/0007-libssc-rotation-vector-gravity.patch` 从四元数导出重力向量
（与加速度计同一坐标系和语义），`patches/0008-ssc-accel-rotation-vector.patch`
让 iio-sensor-proxy 的加速度计后端改用该 5 Hz 重力信号；原始加速度计仍可用
`ssccli --sensor accelerometer` 读取。陀螺仪和 AK0991x 原始磁场数据可通过
`ssccli` 读取。`nabu-tablet-mode` 只补充缺失的
`SW_TABLET_MODE`，屏幕方向仍由 GNOME/Mutter 根据 SensorProxy 数据决定。开关**只在 Mutter
真正 claim 加速度计后才置 ON**：在 claim 之前置 ON 会让 Mutter 提前
`uninhibit_tracking()`，该 Mutter 就永不 claim、整个会话都不旋转（只能注销重登恢复）。

`patches/0005-ssc-startup-claim.patch` 修的是 `iio-sensor-proxy` 的启动竞态：它先持有
`net.hadess.SensorProxy` 名字、后 `find_sensors()`/`driver_open()`，Mutter 在这段窗口里
claim 会被记录但驱动还不存在、开不了流；补丁在 `name_acquired_handler()` 里对已有 client 的
传感器补 `driver_set_polling(TRUE)`（与热插拔路径一致）。

### 环境光滤波回归验证

`patches/0002-ssc-light-filter.patch` 将 `userspace/nabu-light-filter.h` 接入
SSC 光感后端。滤波使用单调时钟，在传感器停止或关闭时移除定时器。
回归测试覆盖实测范围内的反复波动、短时遮挡、仅单次上报的持续明暗变化、无效值及重置，
以及输出渐变速度、五秒短时变化和事件循环停顿后的步长限制：

```sh
cc -Wall -Wextra -Werror -std=c11 userspace/test-light-filter.c \
  -o /tmp/nabu-test-light-filter $(pkg-config --cflags --libs glib-2.0) -lm
/tmp/nabu-test-light-filter
```

## Production validation

生产 UKI：

```text
path: /dev/sda31:/EFI/ubuntu/6.14.11-nabu-iris-camera1+-build1.efi
SHA256: b0b5078230aa2495d332ecf2ded65f44c46c6ead8fdaf1bea3804417c79ac398
.linux SHA256: 2fef6dfc34df7f96c4e8a63fc18a2b97f649aba85f78948fb3033d2a478c8682
.dtb SHA256: 4efd2f9a316bb81e2e054d72bcfec9d6cd48fe2a8dd4ba5511c07c0c5e239b25
```

验证 boot ID：`1c830a89-178d-4dee-a258-552cd81a8d83`。

- SLPI 在 5.553 秒上线；
- root PD 在 6.189 秒报告 `UP`；
- `hexagonrpcd`、`iio-sensor-proxy` 一次启动成功；
- `HasAccelerometer=true`；
- SLPI crash、watchdog、attach timeout 和 IOMMU fault 为 0；
- 生产 cmdline 的 Iris/Venus 黑名单生效，Camera 正常加载。
