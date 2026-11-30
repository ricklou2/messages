# RickLou Messages

A streamlined, deeply customized build of the open-source [Fossify Messages](https://github.com/FossifyOrg/Messages), with the donation and tamper-detection popups removed and a simplified About page. Package `com.ricklou.messages`; the single APK bundles arm64-v8a, armeabi-v7a and x86_64 and targets Android 16 (API 36).

---

## English

### Highlights

- Send and receive SMS and MMS, with the character counter enabled by default.
- The "move deleted items to recycle bin" switch and its divider are hidden in Settings.
- A clean messaging app with no ads, no purchase prompts and no "modded version" warning.
- The About page keeps only Privacy Policy, Third-party licenses and the version.

### Differences from the official build

- Package name `com.ricklou.messages` (official `org.fossify.messages`), so it can be installed alongside the original.
- Signature/anti-tamper detection and the random fake-version dialog are disabled.
- Donation and ThankYou purchase popups are removed.
- The code `namespace` stays `org.fossify.messages`; only the `applicationId` changes, so in-APK class paths remain `org.fossify.messages.*`.
- A locally patched [Fossify Commons](source/fossify-commons) is wired in through `includeBuild`, replacing the Maven `org.fossify:commons` dependency.

### Download (v1.10.1 / versionCode 25)

The pre-built APK is in the [`bins/`](bins) folder.

| File | Size | MD5 |
|---|---|---|
| `Messages.apk` | ~6.7 MB | `7fef2de344c65247f2300a8ba062c4bd` |

### Build from source

Requirements: JDK 17, Android SDK Platform 36 with build-tools 36.0.0. The Gradle wrapper downloads Gradle and AGP automatically.

```bash
cd source/Messages
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

No keystore is shipped in this repository. To sign a release, set the following environment variables; otherwise the build is produced unsigned:

```bash
export SIGNING_STORE_FILE=/path/to/your.keystore
export SIGNING_STORE_PASSWORD=your_store_password
export SIGNING_KEY_ALIAS=your_key_alias
export SIGNING_KEY_PASSWORD=your_key_password
```

### Repository layout

```
messages/
├── README.md          # This document
├── LICENSE            # GNU GPL v3.0
├── bins/              # Pre-built APK
└── source/
    ├── Messages/      # Application module
    └── fossify-commons/  # Patched shared library
```

---

## 简体中文

### 亮点

- 收发短信与彩信，默认开启字符计数器。
- 设置页隐藏「将已删除项目移至回收站」开关及分隔线。
- 清爽的短信应用，无广告、无购买提示、无「修改版本」警告。
- 关于页仅保留隐私政策、第三方许可与版本。

### 与官方版差异

- 包名 `com.ricklou.messages`（官方 `org.fossify.messages`），可与原版共存安装。
- 关闭签名/反修改检测与随机假版本对话框。
- 移除捐赠与 ThankYou 购买弹窗。
- 代码 `namespace` 保持 `org.fossify.messages`，仅改 `applicationId`，包内类路径仍为 `org.fossify.messages.*`。
- 通过 `includeBuild` 接入本地修改版 [Fossify Commons](source/fossify-commons)，替换 Maven 的 `org.fossify:commons` 依赖。

### 下载（v1.10.1 / versionCode 25）

预编译 APK 位于 [`bins/`](bins) 目录。

| 文件 | 大小 | MD5 |
|---|---|---|
| `Messages.apk` | 约 6.7 MB | `7fef2de344c65247f2300a8ba062c4bd` |

### 从源码构建

环境要求：JDK 17、Android SDK Platform 36 与 build-tools 36.0.0，Gradle 与 AGP 由 wrapper 自动下载。

```bash
cd source/Messages
export JAVA_HOME=/你的/jdk-17/路径
export ANDROID_HOME=/你的/android-sdk/路径
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本仓库不包含任何签名密钥。如需签名发布，请设置以下环境变量，否则构建出未签名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路径
export SIGNING_STORE_PASSWORD=你的仓库密码
export SIGNING_KEY_ALIAS=你的密钥别名
export SIGNING_KEY_PASSWORD=你的密钥密码
```

### 目录结构

```
messages/
├── README.md          # 本文档
├── LICENSE            # GNU GPL v3.0
├── bins/              # 预编译 APK
└── source/
    ├── Messages/      # 应用模块
    └── fossify-commons/  # 修改版共享库
```

---

## 繁體中文

### 亮點

- 收發簡訊與多媒體訊息，預設開啟字元計數器。
- 設定頁隱藏「將已刪除項目移至資源回收筒」開關及分隔線。
- 清爽的簡訊應用，無廣告、無購買提示、無「修改版本」警告。
- 關於頁僅保留隱私權政策、第三方授權與版本。

### 與官方版差異

- 包名 `com.ricklou.messages`（官方 `org.fossify.messages`），可與原版共存安裝。
- 關閉簽章/反修改偵測與隨機假版本對話框。
- 移除捐贈與 ThankYou 購買彈窗。
- 程式碼 `namespace` 保持 `org.fossify.messages`，僅改 `applicationId`，包內類別路徑仍為 `org.fossify.messages.*`。
- 透過 `includeBuild` 接駁本地修改版 [Fossify Commons](source/fossify-commons)，取代 Maven 的 `org.fossify:commons` 依賴。

### 下載（v1.10.1 / versionCode 25）

預編譯 APK 位於 [`bins/`](bins) 目錄。

| 檔案 | 大小 | MD5 |
|---|---|---|
| `Messages.apk` | 約 6.7 MB | `7fef2de344c65247f2300a8ba062c4bd` |

### 從原始碼建置

環境需求：JDK 17、Android SDK Platform 36 與 build-tools 36.0.0，Gradle 與 AGP 由 wrapper 自動下載。

```bash
cd source/Messages
export JAVA_HOME=/你的/jdk-17/路徑
export ANDROID_HOME=/你的/android-sdk/路徑
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本倉庫不包含任何簽章金鑰。如需簽章發布，請設定以下環境變數，否則建置出未簽名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路徑
export SIGNING_STORE_PASSWORD=你的倉庫密碼
export SIGNING_KEY_ALIAS=你的金鑰別名
export SIGNING_KEY_PASSWORD=你的金鑰密碼
```

### 目錄結構

```
messages/
├── README.md          # 本文件
├── LICENSE            # GNU GPL v3.0
├── bins/              # 預編譯 APK
└── source/
    ├── Messages/      # 應用模組
    └── fossify-commons/  # 修改版共享函式庫
```

---

## License

Licensed under the GNU General Public License v3.0, based on [Fossify Messages](https://github.com/FossifyOrg/Messages). See the [LICENSE](LICENSE) file for the full text.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
