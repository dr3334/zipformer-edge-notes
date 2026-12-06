# 第三方来源与许可

Release ZIP 中的第三方内容按各自上游许可分发；许可文本位于 ZIP 的 `licenses/` 目录。未打包 Android SDK/Platform-Tools、联发科 SDK、设备驱动、APK 或实验日志。

| 随附组件 | 上游与版本 | 许可与改动 |
| --- | --- | --- |
| `model/*.mnn`、`model/tokens.txt`、`sample.wav` | [k2-fsa 发布的 2023-02-16 small](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-small-bilingual-zh-en-2023-02-16.tar.bz2)；[同源模型卡](https://huggingface.co/csukuangfj/k2fsa-zipformer-bilingual-zh-en-t)与[样例原件](https://huggingface.co/csukuangfj/k2fsa-zipformer-bilingual-zh-en-t/blob/e2382758de9a0219b4efe682b95af30b399db3b8/test_wavs/0.wav) | 上游模型仓库标注 Apache 2.0。三份 FP32 ONNX 用 MNNConvert 3.6.2 转成 MNN，未量化；词表保留原文件，`sample.wav` 是重命名的原始 `test_wavs/0.wav`。许可：`licenses/MNN-and-Zipformer-Apache-2.0.txt`。 |
| `libMNN.so`、`libMNN_Express.so`、`libc++_shared.so` | [阿里巴巴 MNN 3.6.2 Android 官方 Release](https://github.com/alibaba/MNN/releases/tag/3.6.2) 的 `arm64-v8a` 库 | 与上游 SDK 中的文件逐字节相同。MNN 使用 Apache 2.0；LLVM libc++ 许可与归属见 `licenses/LLVM-libcxx-LICENSE.txt` 及 Android NDK Notices。 |
| `recognize` 内的 Fbank 与 FFT | [kaldi-native-fbank v1.23.1](https://github.com/csukuangfj/kaldi-native-fbank/tree/v1.23.1)、[KissFFT](https://github.com/mborgerding/kissfft/tree/febd4caeed32e33ad8b2e0bb5ea77542c40f18ec)，Android NDK r28b 交叉构建 | Fbank Apache 2.0；KissFFT 相关 C 文件 BSD 3-Clause。许可：`licenses/kaldi-native-fbank-LICENSE.txt`、`licenses/KissFFT-COPYING.txt`、`licenses/KissFFT-BSD-3-Clause.txt`。 |
