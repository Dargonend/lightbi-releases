# LightBI Releases

本仓库是 **LightBI 桌面版的公开发布产物仓库**，仅用于存放自动更新所需的分发文件与元数据，不包含应用源码。

- 源码仓库：[Dargonend/lightbi-desktop](https://github.com/Dargonend/lightbi-desktop)
- 更新清单地址：<https://github.com/Dargonend/lightbi-releases/releases/latest/download/latest.json>
- 客户端平台：Windows x64 (`windows-x86_64`)

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `README.md` | 本说明 |
| `latest.json` | 默认分支上的更新清单**格式示例**，不是正在分发的清单 |

> 客户端实际读取的是每个 Release 附件中的 `latest.json`（`releases/latest/download/latest.json`）。每个版本发布时由源码仓库的 `scripts/release.ps1` 生成并上传，默认分支上的 `latest.json` 仅用于展示字段格式。

## Release 附件

每个版本发布（tag 为 `v<version>`，例如 `v1.0.54`）包含：

- `LightBI_<version>_x64-setup.exe`：NSIS 安装包
- `LightBI_<version>_x64-setup.exe.sig`：安装包的 Tauri 更新签名
- `latest.json`：Tauri Updater 清单

## latest.json 格式

```json
{
  "version": "1.0.54",
  "notes": "本版本更新说明",
  "pub_date": "2026-12-20T12:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<LightBI_1.0.54_x64-setup.exe.sig 的完整内容>",
      "url": "https://github.com/Dargonend/lightbi-releases/releases/download/v1.0.54/LightBI_1.0.54_x64-setup.exe"
    }
  }
}
```

- `version` 必须是合法 SemVer，且高于客户端当前版本才会被判定为可用更新。
- `pub_date` 使用 UTC RFC 3339 时间。
- `signature` 是 `.sig` 文件内容，不是 Base64 转码后的另一份文件内容。
- Updater 会用内置公钥校验 `signature` 与安装包，签名不匹配时不会安装。

## 发布

在 LightBI 源码仓库执行（需要已登录且可访问本仓库的 `gh`）：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\release.ps1
```

私钥仅保存在发布者本机或 CI Secret 中，**切勿上传到本仓库或写入源码**。客户端只包含用于验签的公钥，不包含任何 GitHub Token。
