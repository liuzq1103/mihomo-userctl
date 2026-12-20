# 1.5.2 release notes / 发布说明

## Subscription import

- URL downloads identify as `Clash` so providers that negotiate by client type return Clash YAML.
- Base64 lists of VLESS, VMess, Trojan and Shadowsocks share links are converted to a `proxies`-only preview before the existing validation and transaction checks.
- Unsupported scalar responses now explain that the source must be Clash YAML or a supported share-link list.

## TUI and workspace

- Subscription inputs advertise Clash YAML and Base64 support.
- Ignored temporary build, test and release artifacts were removed from the project root. User-owned `outputs/`, `rel-staging/`, `paseo.json` and the quick-start note were retained.

