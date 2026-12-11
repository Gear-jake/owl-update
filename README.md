# OWL 更新通道（owl-update）

这个仓库只做一件事：**存放 OWL 启动器的版本更新清单与安装包**。

它不含源码。源码在私有仓库 `Gear-jake/owl-android`。

---

## 里面有什么

| 文件 | 作用 |
|---|---|
| `owl-launcher.json` | **更新清单**。App 启动时会拉这份文件，比对 `versionCode` 决定是否提示更新 |
| `docs/manifest-schema.md` | 清单字段的完整定义（每个字段什么含义、哪些必填） |
| `docs/publish-checklist.md` | 发一次版的操作清单（哪几步、哪步容易漏） |
| Releases（附件） | 每个版本的 `OWL-<版本>.apk` |

安装包**不放仓库文件树**，只作为 Release 附件：

- 仓库文件走 raw，单文件上限 100 MiB，且 raw 不计入 Release 配额，但**下载会 302 到 CDN、大文件容易断**
- Release 附件单文件上限 2 GB，是发大包的正路

清单里的 `url` 字段就指向 Release 附件的直链：

```
https://github.com/Gear-jake/owl-update/releases/download/v<版本>/OWL-<版本>.apk
```

---

## 客户端怎么读

`src/components/updater.ts` 里维护候选清单地址数组。读到的清单会：

1. 校验 `sig`（清单签名，见 `docs/manifest-schema.md`）
2. 比对 `versionCode`（不是版本号字符串）
3. 从 `url` / `urls` 里挑一条能下的地址下载
4. 用清单里的 `sha256` 校验下载结果

所以**清单和安装包是两层独立的冗余**：清单位置可以换，包可以有多个下载源。

---

## 现状

- 当前线上通道：Gitee `gear-jake/owl-update`（历史遗留，raw 有 10 MiB 限制，大包只能走 Release 附件）
- 本仓库：新建的 GitHub 通道，**尚未接入客户端**，等下一次发版时切换

未接入时不放 `owl-launcher.json`，避免任何客户端误读。
