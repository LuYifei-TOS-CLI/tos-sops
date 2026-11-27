# sops for TerraMaster TOS

使用 `sops` 在配置文件中加密或解密字段值。上游开发者为 The SOPS Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-sops/releases)

示例使用本地 age 身份。安装 age 后，在自己的工作目录运行这些命令，加密一份示例 JSON 并把解密结果另存。

```sh
umask 077
age-keygen -o identity.txt
printf '%s\n' '{"value":"example"}' > config.json
sops encrypt --age "$(age-keygen -y identity.txt)" config.json > config.enc.json
SOPS_AGE_KEY_FILE="$PWD/identity.txt" sops decrypt config.enc.json > restored.json
```

## 隐私与来源

示例在 TNAS 上使用本地密钥。密文保留 JSON 的字段名并加密对应的值，解密输出和私钥由用户保管。配置云 KMS 等远程后端时，SOPS 会与所选服务通信。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/getsops/sops) · [二进制发行](https://github.com/getsops/sops/releases/tag/v3.13.3)
