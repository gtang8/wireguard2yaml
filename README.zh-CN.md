# WireGuard 转 Clash YAML

在浏览器本地把 WireGuard 节点转换成 Clash / Mihomo 可用的 YAML。

**在线使用：** https://gtang8.github.io/wireguard2yaml/

Netlify 镜像：https://wireguard2yaml.netlify.app/

## 功能

- 粘贴或拖入多个 `.conf`（多 Peer、多段拼接）或 `wireguard://` 链接，支持 WARP reserved 与 AmneziaWG 参数。
- 生成完整配置、proxies 片段或仅节点列表。
- 支持自定义 subconverter `.ini` 规则配置，默认 ACL4SSR Mini。
- 私钥只在浏览器本地处理，不上传。
