# OCI/Docker Images

## MCP Sandboxes

Link: https://github.com/debilosaurus/oci/packages

| | NAME | WORKSPACE | SERVER | PACKAGES |
| :--- | :--- | :--- | :--- | :--- |
| :green_circle: | `mcp-python-apk` | `/work/python` | `mcp-python-interpreter` | `tini,uv,python3`<br>`numpy,sympy,matplotlib,pillow` |
| :yellow_circle: | `mcp-vlang-apk` | `/work/vlang` | `v mcp` | `tini,git,tcc,gcc`  |
| :red_circle: | `mcp-golang-apk` | `/work/golang` | `golang-mcp` | `tini,git,go`  |

Usage eg. in Strata with Docker:
- MCP-Command, Linux: `/usr/bin/docker`
- MCP-Command, Windows: `C:\Program Files\Docker\Docker\resources\bin\docker.exe`
- Args: `run --rm --interactive --network none <image>`
- Image: `ghcr.io/debilosaurus/oci/mcp-<lang>-apk`
