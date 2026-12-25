# 安装包校验

[安装包下载](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra-Classic/releases/tag/v5.2.22) · [SHA-256 校验表](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra-Classic/releases/download/v5.2.22/SHA256SUMS.txt) · [Mac 教程](Mac.md) · [Windows 教程](Windows.md)

下载与电脑对应的完整 ZIP，按教程第一节核对 SHA-256。只解压外层，在安装目录执行安装器的 `files` 命令，确认显示 `SIGNATURE OK` 且文件检查通过。校验不通过时停止操作，重新获取同一发行包。

| 文件 | SHA-256 |
|---|---|
| `CarPlay-Ultra-5.2.22-Windows-x64.zip` | `02feae6576634ecf21a694d5eb4210b54f9ac8b9947d1fc069de27710a3d04ca` |
| `CarPlay-Ultra-5.2.22-macOS-Universal.zip` | `99e86b8ac99f576ce71a32247002dc8ce43f41c494474a0a90fbc21ddeb394b6` |
| `Ultra-public.pem` | `d987c1d8430182edbda703306c597c9d2ad236b5f9972275a21ec4839e2558d8` |
| `Ultra.zip` | `e0f6da96b1a66f508821a1f4fb33ff2b3bb3d5ac1056edf61f176cfec718424d` |
| `Ultra.zip.sig` | `9ade85cf8df22e7717bbd4795ff78d8c9ef08b5880bc32f497f697ff454a6858` |

## 单独核对数据包



安装器内置 Ed25519 公钥。原始公钥十六进制值为 `a4745730b8fe6078a8a467e10f14d59abd6f0009c24a1083d7fa15dca67f6eb1`。如需独立核对，可下载 [数据包](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra-Classic/releases/download/v5.2.22/Ultra.zip)、[签名](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra-Classic/releases/download/v5.2.22/Ultra.zip.sig) 和 [公钥](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra-Classic/releases/download/v5.2.22/Ultra-public.pem)，放在同一目录，用支持 Ed25519 的 OpenSSL 执行下方命令。

```sh
openssl pkeyutl -verify -pubin -inkey Ultra-public.pem -rawin -in Ultra.zip -sigfile Ultra.zip.sig
```

成功时会显示 `Signature Verified Successfully`。签名仅覆盖内层数据包，外层 ZIP 需单独核对摘要。

### 微信赞赏

感谢车友们分享用车体验。赞赏完全自愿。

<img src="../images/wechat-appreciation.jpg" width="220" alt="一二三亖的微信赞赏码">
