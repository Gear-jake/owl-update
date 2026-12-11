# OWL 更新清单：字段定义与托管方式

> **这份文档是历史版本**，最初写的是「Gitee 主 + 星空社 备」那套托管方案。
> 清单本身（`owl-launcher.json`）的字段定义、签名规则、比较逻辑仍然完全有效，
> 托管位置已改为本仓库（GitHub）——见文首「代码里写死的地址」一节与实际 `updater.ts` 的差异。
> 只把这里当**清单 schema 参考**读，不要照抄「建 Gitee 仓库」那几步。

启动器「设置 → 检查更新」会拉一个 JSON 判断有没有新版本。国内首选 **Gitee**：
raw 链接匿名可读、没有 GitHub 那种 404 / 限速问题。

## 一次性准备：建 Gitee 仓库

1. 登录 https://gitee.com ，右上角 **+ → 新建仓库**
2. 仓库名：**`owl-update`**（必须叫这个，代码里写死了）
3. **开源/公开**（不要私有，私有要 token）
4. 不要勾选「使用 Readme 初始化」—— 空仓库就行
5. 建好后记下地址：`https://gitee.com/Gear-jake/owl-update.git`

> 如果用户名不是 `Gear-jake`，改 `src/components/updater.ts` 里的
> `GITEE_OWNER`，然后重新打包。

## 代码里写死的地址

```ts
// src/components/updater.ts
export const GITEE_MANIFEST_URL =
  "https://gitee.com/Gear-jake/owl-update/raw/main/owl-launcher.json";
```

启动器会**并行**拉这三个源，取版本号最高的：

1. `https://gitee.com/Gear-jake/owl-update/raw/main/owl-launcher.json` ← Gitee（唯一清单源）
2. `https://api.github.com/repos/Gear-jake/owl-android/releases/latest` ← GitHub API（仓库公开时才有效）

> ⚠️ 2026-12-03：旧文档里的两个星空社备用清单都已经失效——
> `xingkongshe.top/owl-other/launcher/android.json` 是 404；
> `pan.xingkongshe.top/d/lz/...` 那条在源站把前缀从 lz 改成 yd 后也是 404（改 yd 也没人维护）。
> 现在的 `MANIFEST_URLS` 只有 Gitee 一条，别再把清单挂到星空社目录下。

外加 GitHub Releases API（只有仓库公开时对普通用户有效）。

## 发新版本：一条命令

```powershell
cd E:\code\new\工程\wb\owl_andriod\owl-android
powershell -ExecutionPolicy Bypass -File scripts\release.ps1 -Version 1.0.1
```

它会自动：

1. 改三处版本号（`tauri.conf.json` / `tauri.properties` / `updater.ts`）
2. 前端 + Rust + Gradle 构建（约 2 分钟）
3. 算 SHA-256，生成 `owl-launcher.json`
4. 把 APK 和清单推到 Gitee（**只保留最新一个 APK**，Gitee 有体积限制）
5. 验证线上清单确实更新了
6. 打 tag + 建 GitHub Release
7. 把成品拷到 `E:\code\new\OWL-<版本>.apk`

常用参数：

```powershell
# 只重新生成清单并推送，不重编译
... scripts\release.ps1 -Version 1.0.1 -SkipBuild

# 只在本地生成，不推任何远端（测试用）
... scripts\release.ps1 -Version 1.0.1 -DryRun

# Gitee 工作副本换位置
... scripts\release.ps1 -Version 1.0.1 -GiteeDir D:\gitee\owl-update
```

## 清单格式

发版脚本自动生成，长这样：

```json
{
  "schemaVersion": 1,
  "app": "owl-launcher-android",
  "version": "1.0.1",
  "channel": "stable",
  "url": "https://gitee.com/Gear-jake/owl-update/raw/main/OWL-1.0.1.apk",
  "size": 11434726,
  "sha256": "……",
  "releasedAt": "2026-11-08",
  "notes": "见发布页"
}
```

也支持手写最简形式：

```json
{ "version": "1.0.1", "url": "https://…/OWL-1.0.1.apk", "notes": "更新内容" }
```

和数组形式（取第一条 `channel: stable` 的 `.apk`）：

```json
{ "versions": [{ "version": "1.0.1", "channel": "stable", "downloadUrl": "https://…/OWL-1.0.1.apk" }] }
```

## 为什么不会再把 Windows 版当成安卓版

- 只认 `.apk` 结尾的地址，`windows` / `win64` 一律排除
- 按版本号逐段比数字（`1.10.0 > 1.9.0`），不是字符串比
- 拿到的版本号与本地 `APP_VERSION` 比较，**大于才提示**有更新

旧的那份 `launcher_versions.json`（Windows 桌面版，`latest: 2.2.0`）现在会被
`parseManifestJson` 直接拒绝 —— 有单测覆盖（见提交信息里的 16 项验证）。

## Gitee 的坑

| 坑 | 说明 |
|---|---|
| raw 会 302 | `gitee.com/.../raw/...` → `raw.giteeusercontent.com/...?signature=…`。我们的下载器会手动跟随并在跨域时剥掉 Authorization，实测可用 |
| 单文件 100MB | 我们的 APK 约 11MB，没问题。**游戏本体（167MB）不能放 Gitee**，继续用星空社镜像 |
| 仓库体积 | 脚本每次只保留最新一个 APK，自动删旧的 |
| CDN 延迟 | 推完可能几十秒才生效，脚本会等 3 秒再验证，看到 ⚠ 就多等一会儿 |
| 内容审查 | 公开仓库可能被抽查。APK 被拦的话换星空社或 Cloudflare，代码不用改（多源并行） |

## Cloudflare 也一样能用

任何静态托管都行，只要放同一个 json 格式，把地址加进 `MANIFEST_URLS` 即可。
Gitee 和 Cloudflare 可以同时挂，启动器会自动选版本号最高的。

---

## 清单签名（RSA-2048 / SHA-256，已接线）

契约 F（见 `1.2.0-plan.md:133-155`）的实现，2026-11-15 接线完成。

| 项 | 值 |
|---|---|
| 算法 | RSA-2048 / RSASSA-PKCS1-v1_5 / SHA-256（base64 签名 344 字符）|
| 字段 | 顶层 `sig` |
| 签什么 | **整份清单的规范化 JSON（剔除 sig 自身）**，不是只签 version/sha256 |
| 私钥 | `signing\keys\manifest-signing-key.pem`（PKCS#8、无口令、**不在 git 里、只有一份**）|
| 公钥 | `signing\keys\manifest-public-spki.b64` = 客户端 `src/components/manifestKey.ts` 内置的那一串 |
| 发布端 | `scripts/manifest-sign.mjs`（node，零依赖）：`sign` / `verify` |
| 客户端 | `src/components/manifestSig.ts`（Web Crypto 验签）|

### 为什么签整份清单，而不是几个字段

清单里还有 `channel`、`releasedAt` 和 `history`。`history` 直通「版本回退」安装入口
（`updaterCore.ts` 的 `rollbackAvailability` → `updateInstall.ts`），如果只签
`{version, versionCode, size, sha256, urls}`，拿到清单的人就能往 history 里塞任意 APK 地址
+ 对应 sha256，诱导用户"主动回退"安装 —— 而 sha256 校验会通过（比的正是攻击者自己填的值）。
这只比"改最新版"更隐蔽，因为用户是主动点的。

### 规范化规则（发布端与客户端必须逐字节一致）

1. 删掉 `sig` 键
2. 对象 key 按 **UTF-8 字节序**升序（不是 UTF-16 码元序）
3. 数字 / 字符串按 `JSON.stringify` 规则
4. 无任何空白，UTF-8 编码

两侧各有一份实现（`scripts/manifest-sign.mjs` 的 `canonicalize` 与
`src/components/manifestSig.ts` 的 `canonicalize`）。改一处必须同步改另一处，
改完跑一次 `node scripts/manifest-sign.mjs verify <清单>`。

> 好处：客户端验的是"规范化载荷"，不是文件字节 —— git 的换行规范化、Gitee 的 CDN 重排都不影响验签。

### 客户端判定顺序（`updater.ts` → `updateInstall.ts`）

| 状态 | 行为 |
|---|---|
| `ok` | 正常更新 |
| `invalid` | **永远拒绝，不下载**（不允许降级放行）|
| `unsigned` 且版本 < `SIGNED_FLOOR` | 放行（兼容线上老清单），记日志 |
| `unsigned` 且版本 ≥ `SIGNED_FLOOR` | **拒绝**（挡住"删掉 sig 字段退回无签名世界"）|
| `unavailable`（WebView 没有 crypto.subtle）| 放行 + 记日志（攻击者没法通过改清单让它消失）|

`SIGNED_FLOOR` 是**编译进客户端的常量**（`src/components/manifestKey.ts`），现值 `1.4.0`。
它必须在第一个带签名的版本**真正发出去之后**才生效（线上当前是 1.2.1 < 1.4.0，走放行分支）。
改它涉及发版语义，按 AGENTS.md 第一条要先问作者。

### 发布流程里的两个插入点（`scripts/release.ps1`）

1. 清单落盘后立刻签名（`Step "签名清单"`）—— **签不上就 Die**，绝不把无签名清单推上去
2. 推送后的线上校验阶段会下载线上清单再 `verify` 一次 —— 防止 CDN 缓存了旧文件、或推送把字段吃掉

### 手工用法

```bash
# 签一份清单（--key 给绝对路径；工程里的 owl-android 是 junction，相对路径会解析到真身）
node scripts/manifest-sign.mjs sign   "<清单路径>" --key "E:/code/new/工程/wb/owl_andriod/signing/keys/manifest-signing-key.pem"

# 验签（公钥已内联在脚本里，不需要 signing/ 目录）
node scripts/manifest-sign.mjs verify "<清单路径>"
```

### 已知限制与风险

- **私钥无口令、单副本**。丢了的后果：只能换公钥 → 必须发一版新客户端，
  且换钥匙那一版之前的所有清单全部验不过。公钥是数组（`MANIFEST_PUBLIC_SPKI_B64_LIST`），
  可以新旧两把一起放，给旧客户端留过渡期。**建议作者自己另做一份离线备份。**
- 私钥泄露比 APK 签名泄露更好利用（不需要玩家卸载重装，且 versionCode 只增不减）。
- 已实测：签名 → 验签通过 → 改 `sha256` 一个字段 → 验签失败（exit 1）。
- `crypto.subtle` 依赖 secure context。Tauri 安卓页面 origin 是 `http://tauri.localhost`，
  Chromium 将其判为 potentially trustworthy，**但这条需在真机确认一次**（打一行 `!!crypto.subtle` 日志）。

