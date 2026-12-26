# Installation recipe · 部署方式

The QF STUDIO installer interprets [svc-cloud.json](svc-cloud.json) using the following rules. There is no remote setup script.

1. Match the pinned release manifest to the application's bundled copy. Download the selected dependency groups over HTTPS and compare both the byte count and SHA-256 of each artifact.
2. Stage a dedicated QF-SVC folder beside the target. Extract the CPython embeddable ZIP to `python_env/Scripts`. Extract the Windows wheels into `python_env/Lib/site-packages`. The two source archives supply the Python modules for fairseq and antlr4. Package setup scripts are never invoked.
3. Configure the embedded Python search path for the isolated environment. Copy the pywintypes runtime DLL into Scripts. Extract only the worker modules, configuration templates and notices from the pinned upstream SVC archive.
4. Place each selected model and the vocoder configuration at its manifest `target`. The inference group supplies ContentVec and RMVPE. Training adds G and D. The full profile adds the shallow diffusion model and NSF-HiFiGAN.
5. Record file digests. Test the Python imports and a small CUDA computation before recording the environment as active. Restore the earlier installation if activation fails.

The release checksum file covers the published manifest. Individual upstream digests are in the manifest itself. The installed environment needs no system-wide Python or pip changes.

客户端按内置清单核对版本，并从各上游下载所选文件，逐项验证大小和 SHA-256。运行环境在独立的 QF-SVC 目录部署，模型按清单中的目标路径放置。安装后校验 Python 依赖并执行 CUDA 小规模运算。验证失败时恢复原环境。无需修改系统 Python 或全局 pip 设置。
