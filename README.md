# QF STUDIO Runtime

[中文版](#中文说明) · [QF STUDIO](https://github.com/QFeng1207/QF-Voice-Studio) · [Release files](https://github.com/QFeng1207/QF-Studio-Runtime/releases/tag/svc-cu128-v1.0.0) · [Sources and licenses](SOURCES.md)

This repository publishes the pinned **So-VITS-SVC** installation manifest for QF STUDIO v3.8 bate on Windows x64. It contains download URLs, file sizes, SHA-256 digests and installation instructions. The application downloads each component from its original host. No third-party runtime bundles, recordings, voices, private configurations or model weights are hosted here.

### Install

1. Open QF STUDIO and go to **Settings → Model management → Voice → So-VITS-SVC**.
2. Choose inference, training and inference, or a full installation with shallow diffusion. If a local package is already linked, choose the option to install a separate managed environment.
3. Choose a local folder, review [the licenses](SOURCES.md) and start the installation. Allow about **13 GiB** of free space for the first full setup. A supported NVIDIA driver is required.
4. Use the local check to verify the installed files and CUDA. The app can resume a paused download and repair individual base-model files. Trained voice models are managed separately.

The online runtime uses embedded CPython 3.10.11, PyTorch 2.7.1+cu128 and torchaudio 2.7.1+cu128. A full setup downloads 81 files totalling 4,706,889,818 bytes. The client checks the release manifest against its built-in copy and verifies each download. A replacement is activated only after a CUDA check. The [installation recipe](INSTALL.md) describes the layout.

### 中文说明

这里提供 QF STUDIO v3.8 bate 的独立 SVC 安装清单、下载地址、校验值及[部署说明](INSTALL.md)。在线安装会直接从上游获取文件。此仓库不托管第三方整合包、模型权重、用户音色、录音或私人配置。

打开 **设置 → 模型管理 → 语音 → So-VITS-SVC**。可选择仅推理、训练与推理或完整安装。已关联外部整合包时，可继续使用原目录，也可选择「另装工作室版」。安装前请阅读[来源与许可](SOURCES.md)。首次完整安装建议预留 13 GiB，需使用兼容的 NVIDIA 驱动。

安装后可以一键检测、暂停续传和按需补齐底模。生成器、判别器及浅扩散预训练权重采用 **CC BY-NC-SA 4.0**，请遵守署名、非商业使用与相同方式共享条件。底模用于训练，具体角色的音色模型需自行训练或从有权使用的来源导入。
