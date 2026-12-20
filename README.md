# WireGuard to Clash YAML

Convert WireGuard nodes into Clash / Mihomo YAML, entirely in your browser.

**Use online:** https://gtang8.github.io/wireguard2yaml/

Also deployed at https://wireguard2yaml.netlify.app/

## Features

- Paste or drop multiple `.conf` files (multi-Peer, concatenated configs) or `wireguard://` links, including WARP `reserved` and AmneziaWG parameters.
- Generates a full Clash Meta / Mihomo config, a `proxies:` snippet, or a node list only.
- Custom subconverter `.ini` rule config supported; defaults to ACL4SSR Mini.
- Private keys are processed locally in the browser and never uploaded.

Chinese documentation: [README.zh-CN.md](README.zh-CN.md)
