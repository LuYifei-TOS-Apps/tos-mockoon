# Mockoon for TOS

Mockoon CLI runs HTTP mock endpoints from an OpenAPI definition or a Mockoon environment. Use your usual editor to maintain the definition and run it on the NAS.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. From the NAS, request `http://127.0.0.1:19187/status` to try the bundled JSON response.
2. In Docker Manager, open the container terminal and replace `/home/mockoon/api.yaml` with your OpenAPI file. To use an exported Mockoon JSON environment, copy it into the same volume and set the `MOCKOON_DATA_FILE` environment variable to its path. Restart the container to load the change.
3. Back up the Docker volume mounted at `/home/mockoon`. The administrative API is disabled in this package. To make the mock available to other devices, use a trusted HTTPS proxy and permit only intended clients.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机访问 `http://127.0.0.1:19187/status` 查看 JSON 示例。

通过 Docker 管理器，用自己的 OpenAPI 文件替换 `/home/mockoon/api.yaml` 并重启。也可将导出的 Mockoon JSON 环境复制到同一卷后，把 `MOCKOON_DATA_FILE` 环境变量设为该文件的路径。请备份挂载到 `/home/mockoon` 的 Docker 卷。管理 API 默认关闭，其他设备需要通过可信的 HTTPS 代理接入。

[Upstream / 上游项目](https://github.com/mockoon/mockoon) · [CLI guide / CLI 使用文档](https://mockoon.com/tutorials/self-host-mock-api-server-cli/) · [License / 许可证](https://github.com/mockoon/mockoon/blob/v9.10.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
