# nabu-accelerometer

[English](README.md) | **中文**

Xiaomi Pad 5（nabu）的 SLPI/SSC 传感器方案。传感器由 SLPI/SSC 固件管理，Linux 通过
FastRPC、QRTR/QMI 和 libssc 读取数据，不直接访问 SSC SPI 或 Sensor Clock
Controller 寄存器。

## 最终架构

```text
LSM6DSO / TCS3701 / AK0991x -> SLPI/SSC firmware -> FastRPC/QRTR -> libssc
                                             -> iio-sensor-proxy -> desktop
```

内核补丁完成两件事：

- 为 SM8150 SDSP buffer 建立 DSP 所需的高 IOVA alias；
- 在 `FASTRPC_IOCTL_INIT_ATTACH_SNS` 前等待 SLPI root-PD 的 PDR 通知。

正常启动时 root PD 已经上线，因此不会等待；15 秒仅为异常超时。生产 UKI 由
`nabu-main` 统一构建，同时启用 Camera 与 Iris，只通过 cmdline 屏蔽 `venus_core`
（mainline Venus）；`qcom_iris` 正常加载，传感器与视频解码在统一生产内核上已验证
可以共存。仓库内遗留的独立 sensor UKI 构建/安装脚本（`scripts/build.sh`、
`libexec/*production-uki*` 等）会被 `nabu-main` 取代，仅作历史参考。

## 构建

内核基线必须是 `5181e1358ddd6ea8028e841d928942373e6aebc8`，并包含当前 Nabu
Camera/Iris 组合源码。

```sh
UKI_STUB=../.nabu-shared-build.mN6hC8/linuxaa64.efi.stub \
  ./scripts/build.sh \
  ../linux \
  ../.nabu-shared-build.mN6hC8/out \
  ../artifacts
```

最终构建产物只有：

- `nabu-accelerometer-production.efi`；
- `fastrpc.ko`；
- `qcom_pd_mapper.ko`；
- `nabu-tablet-mode`。

当前已验证生产 UKI：

```text
SHA256: b0b5078230aa2495d332ecf2ded65f44c46c6ead8fdaf1bea3804417c79ac398
```

## 安装

目标机的 `/dev/disk/by-partlabel/esp` 是第 31 分区 `/dev/sda31`。生产 UKI 安装到：

```text
/dev/sda31:/EFI/ubuntu/6.14.11-nabu-iris-camera1+-build1.efi
```

将产物放进项目的 `artifacts/` 后，使用统一命令：

```sh
sudo bash scripts/install.sh
```

也可以显式指定：

```sh
sudo bash scripts/install.sh /path/to/artifacts
```

安装器会校验 UKI SHA256、模块名称和 vermagic，备份原默认 UKI，再原子替换第 31
分区中的默认文件。安装完成后重启。

两个固定版本源码包已随仓库保存在 `third_party/`（SHA256 见 [SOURCE.md](SOURCE.md)）。
`nabu-main` 的 build 钩子（`scripts/nabu-build.sh` → `libexec/build-userspace.sh`）
在 `make build` 时把它们编译到 `out/userspace/root`：libssc 打上
`0004-libssc-skip-mocking.patch`、`0006-libssc-blocking-sync-wait.patch` 与
`0007-libssc-rotation-vector-gravity.patch`，iio-sensor-proxy 打上
`patches/0002-ssc-light-filter.patch`、`patches/0003-ssc-gyroscope-magnetometer.patch`、
`patches/0005-ssc-startup-claim.patch` 与 `patches/0008-ssc-accel-rotation-vector.patch`。
生成的 `ssccli`、`libssc.so.2`、`iio-sensor-proxy-ssc` 以及生成的
`net.hadess.SensorProxy.conf` 在 manifest 的 `[artifacts]` 里声明，由 `nabu-main` 收集。
构建是交叉感知的：当内核工具链的目标与构建主机不同时，会自动生成 meson cross file。

`make install` 不再编译任何东西：`scripts/nabu-install.sh` 安装 SLPI 文件系统、
hexagonrpcd（发行版软件包）、**预编译好**的 libssc 与 iio-sensor-proxy，以及
tablet-mode helper，然后配置 systemd/udev。

## 验证

```sh
sudo bash scripts/verify.sh
sudo bash scripts/verify.sh 20   # 每种 SSC 传感器额外采样 20 秒
```

最终真机启动应满足：

- 四个 remoteproc 都为 `running`；
- `hexagonrpcd` 和 `iio-sensor-proxy` 为 active，`NRestarts=0`；
- D-Bus 返回 `HasAccelerometer=true`、`HasAmbientLight=true`、`HasCompass=true`、
  `HasGyroscope=true` 和 `HasMagnetometer=true`；
- 日志没有 SLPI crash、USER-PD watchdog、attach timeout 或 IOMMU fault。

桌面方向接口使用 5 Hz Qualcomm Rotation Vector 导出的重力方向，而不再以 26 Hz 持续
读取 LSM6DSO 原始加速度计：每次 SSC 上报都要经 QRTR/libqmi 唤醒 AP，仅方向就占用约
1.5% CPU（见 `0007`/`0008` 补丁）。原始加速度计仍可用 `ssccli` 读取；TCS3701
环境光传感器和罗盘接口保持不变。LSM6DSO 陀螺仪和 AK0991x 原始磁力计另外通过独立的
D-Bus 接口导出：

```text
net.hadess.SensorProxy.Gyroscope    /net/hadess/SensorProxy/Gyroscope
net.hadess.SensorProxy.Magnetometer /net/hadess/SensorProxy/Magnetometer
```

各自提供 `HasGyroscope`/`HasMagnetometer`、`(ddd)` 类型的
`GyroscopeReadings`/`MagnetometerReadings`（分别为 rad/s 与 µT，取自固件原始值）
以及 `Claim`/`Release` 方法，复用与罗盘相同的 claim/引用计数模型。陀螺仪最高约
26 Hz，其 D-Bus 更新被合并为最多每 20 ms 一次。libssc CLI 仍可直接读取两者：

```sh
ssccli --sensor gyroscope --timeout 10
ssccli --sensor magnetometer --timeout 10
ssccli --sensor light --timeout 10
ssccli --sensor compass --timeout 10
```

### 自动亮度防抖

SSC 环境光后端加入 Nabu 滤波补丁：使用时间平滑，忽略相对已确认目标不超过
25%（至少 4 lux）的波动。当前读数和平滑值都越过阈值后，普通调亮需持续 6 秒，
调暗需持续 12 秒；超过两倍的变化分别缩短为 2 秒和 8 秒。平滑本身也有延迟。
确认新目标后，每 250 毫秒逐步过渡，每步最多改变当前输出的 1.5%
（低照度下最多 0.125 lux），避免等待后突然跳变。首次读数直接上报，释放传感器后重置状态。
定时器保证 SSC 仅在数值变化时发送一次事件，也能完成持续变化确认。

这会改变桌面 D-Bus 的 `LightLevel`；`ssccli --sensor light` 仍可读取未经过此
滤波的光感数据。参数旨在减少恒定照明下的忽明忽暗，实际环境变化需要稍等才能响应。

只更新光感代理、无需重装内核或重启机器：先构建，再安装预编译二进制：

```sh
sudo sh libexec/install-iio-sensor-proxy-ssc.sh \
  out/userspace/root/usr/local/libexec/iio-sensor-proxy \
  out/userspace/root/usr/local/share/dbus-1/system.d/net.hadess.SensorProxy.conf
```

代理重启后，当前 GNOME 会话可能仍保留旧连接，导致收到光感值但背光不再跟随。
在桌面用户的终端执行下列命令，重新连接电源服务（无需 sudo）：

```sh
systemctl --user restart org.gnome.SettingsDaemon.Power.target
```

## 回滚

```sh
sudo bash scripts/restore.sh kernel
sudo bash scripts/restore.sh all
```

`kernel` 只恢复原 UKI；`all` 同时移除 userspace 集成。SLPI registry/calibration
数据始终保留。`libexec/` 中的文件是内部实现，不是用户入口。
