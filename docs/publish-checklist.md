# 发版清单（这个仓库收到一次更新要做的事）

发版 = **先传包，再改清单**。顺序反了会出现「清单说新版本、包还没传」——客户端会下到 404。

---

## 0. 前置检查

- [ ] `gh auth status` 是登录状态（用的是 `Gear-jake` 账号）
- [ ] 源码仓库 `Gear-jake/owl-android` 是**私有**，本仓库是**公开**（更新要能被匿名拉）
- [ ] 本地构建产物存在且**包内含 Rust 后端**：
      `lib/arm64-v8a/libowl_android_lib.so` 必须在 APK 里
      （曾经出现过 `BUILD SUCCESSFUL` 但缺这个 .so 的坏包，装上去闪退）
- [ ] 记下 APK 的 `sha256` 与字节数，清单要用

## 1. 传包：建一个 Release，把 APK 作为附件

```powershell
gh release create v<版本> "<APK路径>" `
  --repo Gear-jake/owl-update `
  --title "OWL 手机版 <版本>" `
  --notes-file "<发版说明.md>" `
  --latest
```

拿到附件直链（清单的 `url` 用这个）：

```
https://github.com/Gear-jake/owl-update/releases/download/v<版本>/OWL-<版本>.apk
```

> 同一个版本号**绝不能重发**。玩家按 `versionCode` 判断更新，重发同版本会让一部分人永远收不到。
> 确实要覆盖时先用 `gh release delete-asset` 删附件，但版本号必须往上走。

## 2. 改清单：`owl-launcher.json`

必填字段（定义详见 `docs/manifest-schema.md`）：

| 字段 | 说明 |
|---|---|
| `version` | **三段**版本号，如 `1.6.0` |
| `versionCode` | `major*1e9 + minor*1e6 + patch*1e3 + 999`，如 1.6.0 → `1006000999` |
| `url` | 刚拿到的 Release 附件直链 |
| `size` | APK 字节数 |
| `sha256` | APK 的 SHA-256（小写十六进制） |
| `releasedAt` | `YYYY-MM-DD` |
| `publishedAt` | 毫秒时间戳，**必须大于上一版**（客户端按它判断「服务器上的包更新」） |
| `history` | 把上一版条目插到数组最前，保留历史以便回滚 |
| `sig` | 清单签名。没签名的清单客户端会判为不可信 |

签名用源码仓库里的 `scripts/manifest-sign.mjs` 生成；**不要手改 `sig`**。

## 3. 校验（本地就能做，别等用户报错）

- [ ] `owl-launcher.json` 能被 JSON 解析
- [ ] `versionCode` 比线上那一版大
- [ ] `url` 用浏览器匿名打开能直接下到包（不是 302 到登录页）
- [ ] 下载回来的文件 `sha256` 与清单一致

## 4. 提交清单

```powershell
git add owl-launcher.json
git commit -m "release: <版本>"
git push
```

推送那一刻，所有装了 OWL 的用户下次检查更新就会看到新版本。

---

## 回滚

1. 把清单里的 `version` / `versionCode` / `url` / `sha256` / `publishedAt` 改回上一版的值
2. `history` 里保留问题版本并标注

客户端不会自动降级，但线上清单回到旧版后，还没升级的人不会再被提示升级。
已经升上去的人需要单独给一版修复包。
