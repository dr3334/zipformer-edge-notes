# Android ARM64：下载后通过 ADB 跑 Zipformer

这个包包含 `02-16 small / MNN CPU FP32` 的 Android 原生运行程序、运行库、模型、词表和中英混读示例。**电脑发 ADB 命令、安卓设备执行识别；不用装 APK，不用在电脑装 MNN，也不用再转换模型。**

## 1. 下载并连接设备

1. 从 [v0.1.0 Release](https://github.com/dr3334/zipformer-edge-notes/releases/tag/v0.1.0) 下载 `zipformer-02-16-small-mnn-fp32-android-arm64-v0.1.0.zip`，解压后在**能看到 `recognize`、`lib`、`model`、`sample.wav` 和 `sample.list` 的目录**打开终端。
2. 电脑安装 [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools#downloads)，确保终端能运行 `adb`。手机开启 USB 调试，用数据线连接并解锁，首次连接新电脑时确认手机上的调试授权。Windows 若还没有把 `adb.exe` 加入 PATH，可在命令中用它的完整路径。
3. 检查设备。下面用 `-d` 选择唯一一台 USB 安卓设备。如果有多台，改用 `adb -s <序列号>`。

```sh
adb devices -l
adb -d shell "getprop ro.product.cpu.abilist; getprop ro.build.version.sdk"
```

第一条应显示 `device`；如果显示 `unauthorized`，先确认手机弹窗。第二条的 ABI 列表应包含 `arm64-v8a`。原生程序按 Android 10（API 29）为目标构建，本 Release 已在 Titan_1（MT6897、Android 16）实测；其他安卓设备以跑通下面的样例为准。

## 2. 推到新设备，运行示例

在上一步的解压目录执行，Windows PowerShell、macOS 或 Linux 终端均可使用：

```sh
adb -d shell "mkdir -p /data/local/tmp/zipformer-edge-v0.1.0"
adb -d push recognize lib model sample.wav sample.list /data/local/tmp/zipformer-edge-v0.1.0/
adb -d shell "cd /data/local/tmp/zipformer-edge-v0.1.0 && chmod 755 recognize && LD_LIBRARY_PATH=./lib ./recognize model sample.list 1 1 0"
```

终端会返回 JSONL。找到 `"kind":"wav"` 的一行，`text` 是识别文本，`ms` 是设备内处理时长。这条示例约 10 秒，可看到含有 `MONDAY`、`TODAY` 和 `TOMORROW` 的中英转写。末尾三个数字分别是**线程数、每条 WAV 重复次数、预热条数**。同一台手机以后再跑，只需最后一条命令，不用重复传模型。若要用已有的另一台设备，先做前两条部署命令。

## 3. 换自己的 WAV

输入需是 **16 kHz、单声道、PCM16 WAV**。把电脑端的 `input.wav` 推到设备，再单独创建一个文件列表，不改动附带样例：

```sh
adb -d push input.wav /data/local/tmp/zipformer-edge-v0.1.0/input.wav
adb -d shell "cd /data/local/tmp/zipformer-edge-v0.1.0 && printf '%s\n' input.wav > input.list && LD_LIBRARY_PATH=./lib ./recognize model input.list 1 1 0"
```

如果推送时报空间不足，先检查 `adb -d shell df -h /data/local/tmp`；运行包和样例解压约 116 MiB。如果执行时报错，先看终端的标准错误和退出码，再核对 ABI、Android API 级别、目录位置和输入 WAV 格式。此入口做文件转写；它不采集电脑或手机的麦克风。
