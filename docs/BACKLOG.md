# Backlog — scripts

Outstanding work on this repository. Conventions come from
[`btc-conventions`](https://github.com/btc-jost/btc-conventions): one section per
area, every item a checkbox, each naming what justifies it.

## Cryptography — survey of 2026-12-29

Found in a read-only survey of every btc repository for a post-quantum review (Simon,
2026-12-29), read off the code and not reproduced, so confirm each before fixing. The rules are
`btc-crypto` in [`btc-conventions`](https://github.com/btc-jost/btc-conventions). Classical
weaknesses come first: a post-quantum layer on top of them protects nothing.

- [ ] **Zabbix agent2 is installed without TLS** (`installer/zabbix-agent2.sh:47`), and the
      proxy uses PSK only when `ZBX_PSK_FILE` is set (`installer/zabbix-proxy.sh:52`). Make PSK
      the default for both. PSK is symmetric, so it is already safe against a quantum computer.
- [ ] **Code runs straight from the internet**: `curl -s https://get.acme.sh | sh`
      (`installer/acme-sh.sh:60`), `source <(wget -qO- https://raw.githubusercontent.com/...)`
      (`framework/installer.func:30-34`, `:105`; `3cx/post-install.sh:21`), and the
      zabbix-release `.deb` installed without a check (`framework/tools.func:68`). Pin versions
      and verify a checksum.
- [ ] **Pin acme.sh's key type** — no `--keylength` anywhere, so the acme.sh default (ec-256
      today) decides.
