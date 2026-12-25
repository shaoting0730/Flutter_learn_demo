# Flutter CI!CD方案概览

**User:** Anonymous  
**Created:** 12/25/2026 21:55:05  
**Updated:** 12/25/2026 22:02:08  
**Exported:** 12/25/2026 22:23:04  
**Link:** [https://chatgpt.com/c/6b2e75b8-bde0-83e8-bd79-6accb5417493](https://chatgpt.com/c/6b2e75b8-bde0-83e8-bd79-6accb5417493)  

## Prompt:
2026/12/25 21:56:15

Flutter当中，CI、CD技术方案都有哪些呢？具体一点。

## Response:
2026/12/25 21:56:19 · gpt-6

> **Searched 11 websites**
>
> 
>
> Worked for 20s

Flutter 项目的 CI/CD 方案比较多，主要包括 **GitHub Actions、GitLab CI/CD、Jenkins、Codemagic、Bitrise、Fastlane** 等。

如果是一个正式的 Flutter 商业项目，我建议把 CI/CD 分成三个层次来理解：

1. **CI（持续集成）**：代码提交后，自动执行依赖安装、代码检查、单元测试、编译构建。
2. **CD（持续交付/持续部署）**：构建完成后，自动签名、打包、上传测试平台，甚至发布到应用市场。
3. **自动化发布管理**：管理证书、签名文件、版本号、环境变量、发布渠道和多环境配置。

先看整体架构：

**开发人员提交代码**

Git Push / Pull Request / Merge

**CI：持续集成**

Flutter 环境准备

依赖安装

静态代码检查

自动化测试

Android / iOS 编译构建

**CD：持续交付**

Android APK / AAB

iOS IPA

代码签名、版本管理、构建产物归档

**发布渠道**

Android 测试平台 / 应用市场

TestFlight / App Store

---

## 一、主流 Flutter CI/CD 技术方案

先区分一个容易混淆的概念：**GitHub Actions、Jenkins 是 CI/CD 平台；Fastlane 是自动化构建与发布工具。** 它们可以组合使用，不是互相替代的关系。

### 1\. CI/CD 平台对比

下面是目前 Flutter 项目比较常见的方案：

| 方案 | 类型 | Flutter 支持 | 部署方式 | 主要特点 |
|--------|--------|--------|--------|--------|
| [GitHub Actions](https://github.com/features/actions?utm_source=chatgpt.com) | 云端 CI/CD | 好 | 云端 | 与 GitHub 深度集成 |
| [GitLab CI/CD](https://about.gitlab.com/solutions/continuous-integration/?utm_source=chatgpt.com) | 云端/自建 | 好 | 云端/本地 | 与 GitLab 仓库集成 |
| [Jenkins](https://www.jenkins.io/?utm_source=chatgpt.com) | 自建 CI/CD | 好 | 自建服务器 | 插件丰富、自由度高 |
| [Codemagic](https://codemagic.io/?utm_source=chatgpt.com) | 移动端 CI/CD | 很好 | 云端 | 专门面向移动应用 |
| [Bitrise](https://bitrise.io/?utm_source=chatgpt.com) | 移动端 CI/CD | 很好 | 云端 | 移动端工作流丰富 |
| [Appcircle](https://appcircle.io/?utm_source=chatgpt.com) | 移动端 CI/CD | 很好 | 云端/自托管选项 | 移动端测试和分发 |
| [Xcode Cloud](https://developer.apple.com/xcode-cloud/?utm_source=chatgpt.com) | Apple CI/CD | 部分 | 云端 | 侧重 Apple 平台 |

### 2\. 每种方案具体怎么工作？

**方案 A：GitHub Actions**

(适合 GitHub 项目)

[![GitHub Actions with Flutter - Pasan Godamune](https://images.openai.com/static-rsc-4/w9v-yqEaya7NRVdlU0T_tGY0dQRE8FAPM15-91r6erxU76KJdyltrO6kH1naPQ6fcp-7WZgl9hvpS7aEcy5HjhmSISTRgcXPva-vnnaoKHHAnc791ZrorBc0pzkfWFtBnA4Fs_R1A4Vs6KxR9-uSpO7fYSEDaWlXGKbCU8k_yH3dudyo0nJ_yzxlymYbLOmK?purpose=fullsize)](https://pasanjg.com/blog/github-actions-with-flutter)

工作流程：

1. Flutter 代码提交 GitHub。
2. GitHub Actions 监听 Push 或 Pull Request。
3. 安装 Flutter SDK。
4. 执行 `flutter pub get`。
5. 执行 `flutter analyze`。
6. 执行 `flutter test`。
7. 构建 Android APK/AAB。
8. 上传构建产物，或者继续执行发布流程。

优点：

- 不需要自己维护 CI 服务器。
- YAML 配置，容易版本管理。
- 可以针对不同分支设置不同工作流。
- 支持 Android 和 iOS（iOS 需要 macOS Runner）。

缺点：

- iOS 构建需要 macOS 环境，资源成本较高。
- 复杂的证书签名和多渠道发布需要额外配置。

**方案 B：GitLab CI/CD**

(适合企业项目)

[![Building Your First GitLab Pipeline: A Step-by-Step Tutorial🚀🚀🚀 - DEV Community](https://images.openai.com/static-rsc-4/CxGHkzj25N6OvyZKVQkTx4TPIeZR1KpZYicBamxd4R4XnPLi8NqqpWUX9V8fQxGBczwbFIAQIMM74rrH-WM2kfhuByHqTo-IQfxAlYhdiKvdRMMe_Yt6q_9Yc63GUMw20AyHj0P_NEkS0fQbODUSCkWixpzqOsBhkFmc8syn0Z79nBdaYJv8jhiltKRxF6mm?purpose=fullsize)](https://dev.to/ankitdevcode/building-your-first-gitlab-pipeline-a-step-by-step-tutorial-563i)

通过项目根目录的 `.gitlab-ci.yml` 定义流水线。

典型阶段：

```yaml
stages:
  - check
  - test
  - build
  - deploy
```

每个 Stage 可以包含多个 Job：

- check：代码检查。
- test：单元测试、Widget 测试。
- build：构建 APK、AAB、IPA。
- deploy：上传测试平台或应用市场。

优点：

- 可以使用 GitLab Runner 自建执行环境。
- 可以使用 Docker。
- 支持企业内部 GitLab。
- 权限、流水线和代码仓库整合比较好。

缺点：

- Runner 需要自己维护（自建时）。
- iOS 同样需要 macOS Runner。

**方案 C：Jenkins**

(适合企业自建环境)

[![Jenkins Pipeline: Streamlining Your CI/CD Workflow](https://images.openai.com/static-rsc-4/Peue_pCIDQs7L7gAGRMX0yOTTCdVUCW9giifPR2dDRzcXcb9rGfzwPhsjvdS6R5Qo8GKt-L4i_yF4HolexgEk_LGcVldtvqNv8H5O0zwkCCstwWwGcSBY_74PRJI8X6fslN2-nX9WBhsjIVV_sh3iFzTPe78X1061jfd3KGLqg3FHtDiHbotxv-4qzY3m7Tk?purpose=fullsize)](https://www.ratheeshcloud.com/post/jenkins-pipeline)

Jenkins 是比较成熟的自动化构建平台。

基本架构：

```text
开发者
  |
  v
Git 仓库
  |
  v
Jenkins Master / Controller
  |
  +---- Android Agent (Linux)
  |         |
  |         +-- Flutter Build
  |         +-- APK / AAB
  |
  +---- iOS Agent (macOS)
            |
            +-- Flutter Build
            +-- Xcode Archive
            +-- IPA
```

核心技术：

- Jenkins Pipeline：定义流水线。
- Jenkinsfile：保存流水线代码。
- Agent：负责实际构建任务。
- Credentials：管理密钥和证书。
- Plugins：扩展构建、通知、部署能力。

优点：

- 可以部署在自己的 Mac、Linux 服务器。
- 不依赖某一家云端 CI 服务。
- 能接入企业内部网络。
- 可以定制复杂的构建流程。

缺点：

- 需要维护 Jenkins 服务。
- 插件兼容性需要管理。
- iOS 构建必须准备 macOS 构建节点。

**方案 D：Codemagic**

(Flutter 专项推荐)

[![Flutter Continuous Integration & Delivery (CI/CD) with Codemagic | Codemagic Blog](https://images.openai.com/static-rsc-4/w4Ev86iJUxm_4O3mYRciKSyAzD1IxbUcZJtzBTTJEUdrEE5OwEzrLPluyvtfhwfMQFT-fz6IpZ5JQ9yDhA3SywUonGlwDugZoFVXCr6wOmR8Hcxj4_w28AG00BSwwWElHGCylNQbpK2m_UL2CHfZoW6I3UifMN_QCBNh93Yc7mvO7GmDq0RLMinYUBmcrzMm?purpose=fullsize)](https://blog.codemagic.io/getting-started-with-codemagic/)

这是专门面向 Flutter、React Native 等跨平台应用的 CI/CD 服务。

典型流程：

```text
GitHub / GitLab
       |
       v
   Codemagic
       |
       +---- Flutter 环境
       |
       +---- Android 构建
       |        |
       |        +-- APK / AAB
       |
       +---- iOS 构建
       |        |
       |        +-- 签名
       |        +-- IPA
       |
       v
  测试分发 / 应用商店
```

优点：

- Flutter 支持比较完善。
- 可以使用 YAML 或图形界面配置。
- Android、iOS 构建和签名流程集成较好。
- 支持自动上传应用商店。

缺点：

- 依赖第三方云端服务。
- 构建资源和使用额度受套餐限制。

官方文档：Codemagic 文档。\[[Continuous delivery with Flutter](https://docs.flutter.dev/deployment/cd?utm_source=chatgpt.com); [Welcome to Codemagic](https://docs.codemagic.io/getting-started/about-codemagic/?utm_source=chatgpt.com)\]

---

## 二、自动化构建与发布工具

这一部分非常重要。

CI/CD 平台负责调度任务，而真正执行 Flutter 编译、签名、上传等操作的工具，可以由其他工具承担。

### 1\. Fastlane
[![How to build the perfect fastlane pipeline for iOS | Runway](https://images.openai.com/static-rsc-4/781nEec4hMad0Y5f0yrfWFGJuuV3_0BOvaptmz_jL06QUT5L9z1WIgslWXDFdDn9lP2XOVIb29QmFGyXs4Ap35rqOXOzjSh4-1YsmOxDTpjxU3-PVf2BD2DP-EVfPudWL7B6n9WibDK0fmYlLsXRHKQwNzk-vXtT5-lkcYMupGHBYQt9EXyYH2kOAvlXO37n?purpose=fullsize)](https://www.runway.team/blog/how-to-build-the-perfect-fastlane-pipeline-for-ios)

[Fastlane](https://fastlane.tools/?utm_source=chatgpt.com) 是移动端自动化发布工具，支持 Android 和 iOS。

它主要解决：

| 功能 | 具体用途 |
|--------|--------|
| 自动签名 | 管理 iOS 证书、Provisioning Profile |
| 自动构建 | 调用 Gradle、Xcode 等构建流程 |
| 自动上传 | 上传 TestFlight、App Store、Google Play |
| 版本管理 | 自动递增 Build Number |
| 截图管理 | 自动化应用商店截图流程 |
| 多环境发布 | 开发、测试、生产渠道 |

常用命令：

```bash
# 安装
brew install fastlane

# 初始化 Android
cd android
fastlane init

# 初始化 iOS
cd ios
fastlane init

# 执行发布任务
fastlane beta
```

Fastlane 的两个核心概念：

- `Fastfile`：定义自动化任务。
- `Match`：管理和同步 iOS 签名证书。

注意：Fastlane 并不是 CI/CD 平台，它可以被 Jenkins、GitHub Actions、GitLab CI 等调用。

### 2\. 其他配套工具

| 工具 | 作用 |
|--------|--------|
| [Firebase App Distribution](https://firebase.google.com/products/app-distribution?utm_source=chatgpt.com) | Android/iOS 测试包分发 |
| [TestFlight](https://developer.apple.com/testflight/?utm_source=chatgpt.com) | iOS 测试版本分发 |
| [Gradle](https://gradle.org/?utm_source=chatgpt.com) | Android 原生构建 |
| [Xcode](https://developer.apple.com/xcode/?utm_source=chatgpt.com) | iOS 原生构建 |
| [Docker](https://docs.docker.com/?utm_source=chatgpt.com) | 构建环境容器化 |
| [Docker Hub](https://www.docker.com/products/docker-hub/?utm_source=chatgpt.com) | 存储构建环境镜像 |

特别注意：

**Android 可以在 Linux Docker 环境中构建，但 iOS 必须使用 macOS + Xcode 环境进行正式构建和签名。**

所以，不能简单地认为一套 Linux Docker 就可以完成 Flutter 的 Android 和 iOS 全平台发布。

---

## 三、Flutter 项目完整 CI/CD 实施方案

假设有一个正式的 Flutter 商业项目，需要同时发布 Android 和 iOS。

我建议采用下面的流程。

### 1\. Git 分支管理

| 分支 | 用途 | CI/CD 操作 |
|--------|--------|--------|
| `develop` | 日常开发 | 代码检查、测试 |
| `feature/*` | 功能开发 | PR 检查 |
| `test` | 测试环境 | 自动构建测试包 |
| `main` | 正式代码 | 正式构建 |
| `release/*` | 发布版本 | 候选版本构建 |

### 2\. CI 阶段

每次代码提交后自动执行：

```bash
# 1. 获取依赖
flutter pub get

# 2. 检查代码
flutter analyze

# 3. 执行单元测试
flutter test

# 4. 构建 Android APK
flutter build apk --release

# 5. 构建 Android AAB
flutter build appbundle --release
```

iOS 构建：

```bash
# 生成 iOS IPA
flutter build ipa --release
```

如果只需要检查 iOS 编译而不进行签名，可以使用：

```bash
flutter build ios --release --no-codesign
```

这里需要注意：iOS 的正式签名、归档和 IPA 导出仍然需要正确配置 Xcode 和 Apple 签名环境。

### 3\. CD 阶段

构建成功后，自动执行发布：

**Android 发布流程**

1. 生成 APK / AAB
2. 使用 Keystore 签名
3. 上传测试分发平台
4. 测试通过后上传 Google Play 或其他应用市场

---

**iOS 发布流程**

1. 生成 Archive
2. 使用 Distribution Certificate 签名
3. 导出 IPA
4. 上传 App Store Connect
5. 分发到 TestFlight
6. 审核通过后发布 App Store

实际项目中，建议把测试分发和正式发布拆成两个独立任务：

- 测试分发：构建成功后自动上传。
- 正式发布：需要人工审批或手动触发。

这样可以避免开发分支的代码意外发布到正式环境。

---

## 四、具体配置示例

以 GitHub Actions 为例，创建：

`.github/workflows/flutter-ci.yml`

下面是一个 Android CI 的基础配置：

```yaml

name: Flutter CI

on:
  push:
    branches: [develop, main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 获取代码
      - name: Checkout
        uses: actions/checkout@v4

      # 安装 Flutter
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true

      # 安装依赖
      - name: Install Dependencies
        run: flutter pub get

      # 代码检查
      - name: Analyze
        run: flutter analyze

      # 单元测试
      - name: Test
        run: flutter test

      # 构建 APK
      - name: Build APK
        run: flutter build apk --release

      # 构建 AAB
      - name: Build AAB
        run: flutter build appbundle --release

      # 保存构建产物
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: flutter-apk
          path: build/app/outputs/flutter-apk/*.apk
```

这份配置实现了：

1. Push 自动触发。
2. 安装 Flutter。
3. 自动检查代码。
4. 自动运行测试。
5. 自动构建 APK 和 AAB。
6. 保存构建产物。

目前它还没有配置 Android 签名、iOS 构建和应用市场上传，需要在此基础上扩展。

---

## 五、Mac 本地 Docker + Jenkins 方案

如果不想依赖 GitHub Actions 等第三方云端服务，可以考虑自建。

整体架构：

**Git 仓库**

GitHub / GitLab / 企业内部 Git

**Mac M4 Pro**

Jenkins Controller

**Android Agent**

(Docker)

Linux + Flutter SDK + Android SDK

---

APK / AAB 构建

**iOS Agent**

(macOS)

Xcode + Flutter SDK + CocoaPods

---

Archive / IPA 构建

**测试分发 / 应用市场**

### 具体组件

| 组件 | 用途 |
|--------|--------|
| Jenkins | 流水线调度 |
| Docker | Android 构建环境 |
| Flutter SDK | Flutter 编译 |
| Android SDK | Android 构建 |
| Xcode | iOS 构建 |
| CocoaPods | iOS 原生依赖 |
| Git | 代码管理 |
| Fastlane（可选） | 自动签名、上传、发布 |

这里有一个重要细节：

你的 Mac M4 Pro 可以作为 Jenkins Controller，同时作为 macOS Agent 构建 iOS。Android 则可以交给 Docker 容器执行。

如果未来增加构建机器，可以把 iOS Agent 独立到另一台 Mac 上。

**国内环境下的特别考虑：**

- GitHub Actions 依赖外部云端 Runner，网络和访问条件需要考虑。
- Jenkins 可以放在内网，依赖管理和构建环境更容易控制。
- Fastlane 不是必须的，如果 RubyGems 或相关服务访问不稳定，可以先使用 Flutter CLI、Gradle 和 Xcode 自带工具完成构建。
- iOS 上传仍然需要正确配置 Apple Developer 相关凭据和网络访问。

---

## 六、各种方案怎么选择？

结合 Flutter 项目的实际开发需求，我会这样选择：

| 使用场景 | 推荐方案 | 原因 |
|--------|--------|--------|
| 个人开发、小型项目 | GitHub Actions | 简单、上手快 |
| GitLab 企业项目 | GitLab CI/CD | 仓库与流水线一体化 |
| 国内企业、内网部署 | Jenkins | 自主可控 |
| 专门做 Flutter 发布 | Codemagic | 移动端流程集成度高 |
| 大型移动端团队 | Bitrise | 移动端自动化能力丰富 |
| 已经有 Jenkins | Jenkins + Fastlane | 无需更换现有平台 |
| 只做 iOS 自动构建 | Xcode Cloud | Apple 生态集成 |

### 我更推荐的三种组合

(方案一：自主可控)

**Jenkins + Docker + Flutter SDK + Xcode**

- Android：Docker 构建。
- iOS：Mac Agent 构建。
- 发布：脚本调用 Gradle、Xcode。
- 特点：适合国内企业和自建环境。
  
  ---
  
  (方案二：开发效率优先)
  
  **GitHub Actions + Fastlane**
- CI：GitHub Actions。
- 构建：Flutter SDK。
- 发布：Fastlane。
- 特点：配置简单，适合 GitHub 项目。
  
  ---
  
  (方案三：移动端专用)
  
  **Codemagic**
- CI：Codemagic。
- Android/iOS：云端构建。
- 签名：平台管理。
- 发布：自动分发。
- 特点：减少 CI 环境维护工作。

## 七、实际项目中还需要注意什么？

正式使用 CI/CD 时，有几个问题不能忽略：

| 问题 | 解决方案 |
|--------|--------|
| Flutter 版本不一致 | 固定 Flutter SDK 版本 |
| 依赖版本变化 | 提交 `pubspec.lock` |
| Android 签名 | Keystore + 环境变量 |
| iOS 签名 | Certificate + Provisioning Profile |
| API 地址切换 | `--dart-define` 或环境配置 |
| 多渠道打包 | Flavor |
| 版本号管理 | 自动递增 Build Number |
| 构建速度慢 | Docker 缓存、Pub 缓存、Gradle 缓存 |
| 密钥泄露 | CI Secrets / Credentials |
| 正式版误发布 | 增加人工审批 |

尤其是证书和密钥：

- 不要把 `.jks`、`.p12`、API 私钥直接提交到 Git。
- 不要把密钥写进 Jenkinsfile 或 YAML。
- 使用 Jenkins Credentials 或 CI 平台的加密变量。
- 正式发布和测试发布使用不同的权限控制。

## 八、官方学习资料

建议从这些资料入手：

1. Flutter 官方 CI/CD 指南：Flutter 持续交付整体介绍。
2. Flutter 官方测试指南：单元测试、Widget 测试和集成测试。
3. [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/?utm_source=chatgpt.com)：Jenkins 流水线。
4. [Fastlane 官方文档](https://docs.fastlane.tools/?utm_source=chatgpt.com)：自动签名与发布。
5. [GitHub Actions 官方文档](https://docs.github.com/en/actions?utm_source=chatgpt.com)：工作流配置。

---

## 九、我建议你实际落地的方向

考虑到你使用 Flutter，同时有 Mac M4 Pro，也涉及 Android、iOS 双端构建，我比较推荐：

**Jenkins + Docker（Android）+ macOS Agent（iOS）+ Flutter CLI。**

初期先不引入 Fastlane，等自动构建稳定后，再考虑增加自动签名、TestFlight 上传和应用市场发布。

这样可以把问题拆开，逐步实现，不需要一开始就搭建非常复杂的系统。

我想进一步确认一个关键问题：

**你希望最终实现哪一种自动化程度？**

**1\. CI/CD 自动化目标**

只自动编译：自动检查、测试、生成 APK / IPA

自动测试发布：构建后自动上传测试平台、TestFlight

完整自动化：从代码提交到应用市场发布

---

**2\. 目标平台**

Android + iOS

仅 Android

仅 iOS

---

**3\. 部署环境**

Mac M4 Pro 本地 Docker + Jenkins

Linux 服务器 + Jenkins

GitHub Actions / GitLab 云端

本地 + 云端混合部署

[根据我的选择生成完整实施方案]

## Prompt:
2026/12/25 22:00:01

请根据以下选择，给我完整的 Flutter CI/CD 落地方案、项目目录、配置文件和逐步操作命令。自动化目标：完整自动化发布；平台：Android+iOS；部署环境：Mac M4 Pro 本地 Docker + Jenkins

## Response:
2026/12/25 22:00:07 · gpt-6

> **Planning the CI/CD architecture**
>
> I’m designing a Jenkins-based pipeline for Flutter on Apple Silicon, separating Dockerized Android builds from a macOS iOS agent. I’ll account for signing, secrets, artifact storage, automated store uploads, and the fact that final store publication still requires review.
>
> **Planned the CI/CD architecture**
>
> 
>
> **Specifying signing details**
>
> I’m mapping Jenkins credentials to platform-specific signing inputs: Android keystore secrets, Apple certificates and profiles, and App Store Connect API credentials. I’m also keeping signing files mounted temporarily rather than permanently stored in build images.
>
> **Automating release uploads**
>
> I’m choosing native Kotlin DSL signing for Android, temporary Apple signing imports, and direct store APIs for uploads. I’m distinguishing upload automation from final review approval, especially for Apple releases.
>
> **Specified signing details and automated release uploads**
>
> 
>
> **Finalizing the pipeline**
>
> I’m assembling the Jenkinsfile and helper scripts around the existing repository structure: Android builds in an ARM64 container, iOS builds on macOS, credential cleanup, artifact archiving, and tag-triggered uploads.
>
> **Finalized the pipeline**
>
> 
>
> **Searched 4 websites**
>
> 
>
> Worked for 1m 27s

# Flutter 完整 CI/CD 落地方案：Mac M4 Pro + Docker + Jenkins

这次我们按照一个真正可以用于商业项目的架构来搭建，而不是只实现一个简单的 APK 自动编译。

你的目标是：

- 开发人员提交 Flutter 代码。
- Jenkins 自动检测代码变更。
- 自动执行代码检查、测试。
- 自动构建 Android APK/AAB。
- 自动构建 iOS IPA。
- 自动完成 Android/iOS 签名。
- 自动上传 Android 测试或正式发布渠道。
- 自动上传 iOS TestFlight。
- 正式发布时执行审批控制。
- 保留构建记录、版本号、构建产物和日志。

我建议采用下面这套架构：

## 整体技术架构

**GitHub / GitLab**

代码仓库、Push、Tag、Webhook

**Jenkins Controller**

(Docker 容器)

流水线调度、凭据管理、构建记录

**Android Agent**

(Docker)

Flutter SDK

Android SDK

Gradle / JDK

---

APK / AAB

**iOS Agent**

(macOS 原生)

Flutter SDK

Xcode

CocoaPods

---

IPA

**自动分发与发布**

Android 测试分发 / Google Play

TestFlight / App Store Connect

## 一、为什么要采用这种架构？

有一个关键技术限制：

**Android 和 iOS 的构建环境不能完全使用同一种 Docker 容器。**

| 构建任务 | 环境 | 原因 |
|--------|--------|--------|
| Flutter Android | Linux Docker | Android SDK、JDK、Gradle 可以在 Linux 运行 |
| Flutter iOS | macOS 原生 | 必须依赖 Xcode、Apple 签名工具 |
| Jenkins 管理 | Docker | 负责调度和管理流水线 |
| iOS 签名 | macOS Keychain | 需要系统证书和 Provisioning Profile |

因此：

- Jenkins Controller 运行在 Docker。
- Android 构建放在 Linux Docker 容器。
- iOS 构建放在 Mac 原生环境。
- 两个构建节点由 Jenkins 统一调度。

这样既能利用 Docker 的环境隔离，又能满足 Apple 的构建要求。

## 二、需要安装的技术组件

| 组件 | 用途 | 安装位置 |
|--------|--------|--------|
| Docker Desktop | 容器管理 | Mac |
| Jenkins | CI/CD 管理 | Docker |
| Flutter SDK | Flutter 编译 | Docker + Mac |
| Android SDK | Android 编译 | Docker |
| JDK | Android 编译 | Docker |
| Xcode | iOS 编译 | Mac |
| CocoaPods | iOS 依赖 | Mac |
| Git | 代码管理 | Mac |
| Jenkins Agent | 远程构建执行 | Mac |
| Google Play API | Android 发布 | Jenkins |
| App Store Connect API | iOS 上传 | Jenkins |

建议先搭建构建环境，再处理签名和自动发布。不要把所有环节一次性堆在一起，否则出现问题时不容易定位。

---

## 三、第一步：Mac 安装基础环境

以下命令默认使用 macOS 终端，Mac M4 Pro（Apple Silicon）。

### 1\. 安装 Docker Desktop

官方地址：

[Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/?utm_source=chatgpt.com)

安装完成后：

```bash
docker --version
docker compose version
```

检查 Docker 架构：

```bash
docker info --format '{{.Architecture}}'
```

M4 Pro 通常显示：

```text
aarch64
```

### 2\. 安装 Git、Java 和其他基础工具

```bash
brew install git
brew install openjdk@21
brew install cocoapods
brew install python
```

检查：

```bash
git --version
java -version
pod --version
python3 --version
```

Jenkins 当前 LTS Docker 镜像可以使用 JDK 21。\[[Docker](https://www.jenkins.io/doc/book/installing/docker/?utm_source=chatgpt.com); [Installing Jenkins](https://www.jenkins.io/doc/book/installing/?utm_source=chatgpt.com)\]

### 3\. 安装 Flutter SDK

如果 Mac 已安装 Flutter，可以跳过。

```bash
brew install --cask flutter
```

检查：

```bash
flutter --version
flutter doctor -v
```

检查 Xcode：

```bash
xcodebuild -version
xcode-select -p
```

如果没有安装 CocoaPods：

```bash
sudo gem install cocoapods
```

建议先保证：

```bash
flutter doctor -v
```

没有影响 iOS 构建的错误。

### 4\. 建立 CI/CD 工作目录

```bash
mkdir -p ~/flutter-cicd
cd ~/flutter-cicd

mkdir -p jenkins
mkdir -p docker/android
mkdir -p scripts
```

最终工作目录：

```text
~/flutter-cicd/
├── jenkins/
├── docker/
│   └── android/
└── scripts/
```

---

## 四、第二步：Docker 部署 Jenkins

这里使用 Jenkins 官方 LTS 镜像。

官方文档：Jenkins Docker 安装指南。

### 1\. 创建 Docker Compose 配置

在 `~/flutter-cicd/jenkins/` 创建 `compose.yaml`：

```yaml

services:
  jenkins:
    image: jenkins/jenkins:lts-jdk21
    container_name: flutter-jenkins
    restart: unless-stopped

    ports:
      - "8080:8080"
      - "50000:50000"

    volumes:
      - jenkins_home:/var/jenkins_home

    environment:
      JAVA_OPTS: "-Duser.timezone=Asia/Shanghai"

volumes:
  jenkins_home:
```

说明：

- 8080：Jenkins Web 管理页面。
- 50000：传统 Jenkins Agent TCP 通信端口，本方案使用 WebSocket Agent 时不需要开放它。
- `jenkins_home`：保存 Jenkins 数据、插件和配置。

### 2\. 启动 Jenkins

```bash
cd ~/flutter-cicd/jenkins

docker compose up -d
```

查看运行状态：

```bash
docker compose ps
```

查看初始密码：

```bash
docker exec flutter-jenkins \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

打开浏览器：

[打开本地 Jenkins](http://localhost:8080/?utm_source=chatgpt.com)

完成初始化：

1. 输入初始密码。
2. 选择安装推荐插件。
3. 创建管理员账户。
4. 完成 Jenkins 初始化。

### 3\. 安装 Jenkins 插件

进入：

`Manage Jenkins → Plugins → Available plugins`

建议安装：

| 插件 | 用途 |
|--------|--------|
| Pipeline | 流水线 |
| Git | Git 仓库 |
| GitHub | GitHub 集成 |
| Credentials Binding | 凭据注入 |
| SSH Build Agents | SSH Agent（可选） |
| Pipeline Stage View | 流水线阶段展示 |
| Workspace Cleanup | 清理工作空间 |
| Timestamper | 日志时间戳 |
| Build Timeout | 构建超时控制 |

注意：不要为了运行 Docker 就直接把整个 Docker Socket 无限制暴露给 Jenkins Controller。Docker Socket 基本相当于宿主机的高权限控制入口。本方案把 Docker 命令放在 Mac Agent 上执行，避免让 Controller 直接管理宿主机 Docker。

---

## 五、第三步：配置 Jenkins Mac Agent

这是整个方案中最重要的部分。

因为 iOS 需要 Xcode，所以我们需要让 Jenkins 能够在 Mac 原生系统上执行命令。

### 1\. 创建 Agent 专用用户（推荐）

可以使用一个专门的 macOS 用户运行 Agent，减少权限混用。

初期测试也可以使用当前登录账户，但正式使用建议单独创建。

确保 Agent 用户能够执行：

```bash
docker
flutter
xcodebuild
pod
security
```

### 2\. Jenkins 创建节点

进入：

`Manage Jenkins → Nodes → New Node`

填写：

| 配置项 | 值 |
|--------|--------|
| Node name | mac-ios |
| Type | Permanent Agent |
| Remote root directory | `/Users/你的用户名/jenkins-agent` |
| Labels | `mac-ci` |
| Usage | Only build jobs with label expressions matching this node |
| Launch method | Launch agents via inbound agents |

创建后，在节点页面获取 Agent 的启动命令和 Secret。

### 3\. 下载 Agent 程序

在 Mac 终端：

```bash
mkdir -p ~/jenkins-agent
cd ~/jenkins-agent

curl -O http://localhost:8080/jnlpJars/agent.jar
```

### 4\. 启动 Agent

使用 Jenkins 节点页面显示的实际 Secret 和 Agent 名称：

```bash
java -jar ~/jenkins-agent/agent.jar \
  -url http://127.0.0.1:8080/ \
  -secret YOUR_AGENT_SECRET \
  -name mac-ios \
  -webSocket \
  -workDir ~/jenkins-agent
```

其中 `YOUR_AGENT_SECRET` 必须替换为 Jenkins 生成的值。

Jenkins 支持通过 WebSocket 建立 Inbound Agent 连接。\[[Using Jenkins agents](https://www.jenkins.io/doc/book/using/using-agents/?utm_source=chatgpt.com)\]

### 5\. 验证 Agent

在 Jenkins：

`Manage Jenkins → Nodes`

应该看到：

(Online) `mac-ios`

然后可以创建一个测试 Pipeline：

```groovy
pipeline {
    agent {
        label 'mac-ci'
    }

    stages {
        stage('Environment') {
            steps {
                sh 'uname -a'
                sh 'flutter --version'
                sh 'xcodebuild -version'
                sh 'docker --version'
            }
        }
    }
}
```

如果这些命令都能正常执行，说明 Jenkins 已经可以使用 Mac 原生构建环境。

**重要：** 如果希望 Mac 重启后 Agent 自动恢复，需要把 Agent 启动命令配置成 macOS LaunchAgent，并使用 Agent 专用用户登录会话。下面的完整方案先以手动启动、验证为准。

---

## 六、第四步：建立 Android Docker 构建环境

Android 采用 Docker 隔离，避免 Mac 本地 SDK 版本变化影响构建。

### 1\. 创建 Dockerfile

文件位置：

`~/flutter-cicd/docker/android/Dockerfile`

```dockerfile

FROM ghcr.io/cirruslabs/flutter:stable

WORKDIR /workspace

ENV CI=true

RUN flutter doctor -v

CMD ["bash"]
```

这里使用 Cirrus Labs 提供的 Flutter 构建镜像。

正式使用时建议将 `stable` 替换成经过验证的具体 Flutter 版本标签，并固定镜像 Digest，避免镜像更新导致构建结果发生变化。

### 2\. 构建镜像

```bash
cd ~/flutter-cicd/docker/android

docker build \
  -t flutter-android-ci:latest .
```

### 3\. 验证 Docker 环境

```bash
docker run --rm \
  flutter-android-ci:latest \
  flutter --version
```

检查 Android SDK：

```bash
docker run --rm \
  flutter-android-ci:latest \
  flutter doctor -v
```

如果 Android SDK 许可尚未接受：

```bash
docker run --rm \
  flutter-android-ci:latest \
  flutter doctor --android-licenses
```

按照提示接受许可。

### 4\. 验证容器架构

```bash
docker image inspect flutter-android-ci:latest \
  --format '{{.Architecture}}'
```

M4 Pro 推荐使用 ARM64 原生镜像，避免不必要的 x86 模拟开销。

---

## 七、第五步：Flutter 项目增加 CI/CD 配置

假设你的 Flutter 项目名称为：

`my_flutter_app`

项目结构调整为：

**my\_flutter\_app/**

android/

ios/

lib/

test/

ci/

android-build.sh

ios-build.sh

publish-google-play.py

.github/（可选）

Jenkinsfile

pubspec.yaml

.gitignore

### 1\. Android 签名配置

先在安全的本地环境生成 Android 上传密钥：

```bash
keytool -genkeypair \
  -v \
  -keystore upload-keystore.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias upload
```

不要把这个文件提交到 Git。

在 Flutter 项目中的 `android/app/build.gradle.kts` 增加签名配置。

如果项目使用的是 Groovy 文件 `build.gradle`，语法需要相应转换。

```kotlin

import java.util.Properties

android {
    signingConfigs {
        create("release") {
            storeFile = file(
                System.getenv("ANDROID_KEYSTORE_PATH")
                    ?: "upload-keystore.jks"
            )

            storePassword =
                System.getenv("ANDROID_STORE_PASSWORD")

            keyAlias =
                System.getenv("ANDROID_KEY_ALIAS")

            keyPassword =
                System.getenv("ANDROID_KEY_PASSWORD")
        }
    }

    buildTypes {
        getByName("release") {
            signingConfig =
                signingConfigs.getByName("release")
        }
    }
}
```

注意：

- 不要同时保留冲突的旧 release 签名配置。
- 需要确认 Gradle 文件使用 Kotlin DSL。
- 正式构建时必须提供完整的签名环境变量。

Flutter 官方的 Android 发布指南也要求使用上传密钥对发布包签名。\[[Build and release an Android app](https://docs.flutter.dev/deployment/android?utm_source=chatgpt.com)\]

### 2\. iOS 签名配置

需要准备：

| 文件/信息 | 用途 |
|--------|--------|
| Apple Distribution `.p12` | iOS 发布证书 |
| `.mobileprovision` | App Store Distribution Profile |
| P12 密码 | 解锁证书 |
| Team ID | Apple 开发团队 |
| Bundle ID | App 唯一标识 |
| App Store Connect Key ID | 上传 API |
| Issuer ID | API 发行者 |
| `.p8` 私钥 | API 身份验证 |

这些文件不要提交到 Git。

Xcode 工程中的 Runner、Notification Extension 等目标，如果存在，都需要配置对应的 Bundle ID 和签名 Profile。

### 3\. iOS ExportOptions.plist

在项目的 `ios/ExportOptions.plist` 创建：

```xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store-connect</string>

    <key>destination</key>
    <string>export</string>

    <key>signingStyle</key>
    <string>manual</string>

    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>

    <key>provisioningProfiles</key>
    <dict>
        <key>com.example.my_flutter_app</key>
        <string>YOUR_PROFILE_NAME</string>
    </dict>
</dict>
</plist>
```

将：

- `YOUR_TEAM_ID` 替换成 Apple Team ID。
- `com.example.my_flutter_app` 替换成实际 Bundle ID。
- `YOUR_PROFILE_NAME` 替换成 Provisioning Profile 名称。

如果有多个 Extension，需要为每个 Bundle ID 配置对应 Profile。

---

## 八、第六步：编写 Android 自动构建脚本

创建：

`ci/android-build.sh`

```bash

#!/usr/bin/env bash
set -euo pipefail

echo "===== Android Build Start ====="

cd /workspace

echo "Flutter version:"
flutter --version

echo "Install dependencies"
flutter pub get

echo "Analyze"
flutter analyze

echo "Run tests"
flutter test

echo "Build APK"
flutter build apk \
  --release \
  --build-name="${BUILD_NAME}" \
  --build-number="${BUILD_NUMBER}"

echo "Build AAB"
flutter build appbundle \
  --release \
  --build-name="${BUILD_NAME}" \
  --build-number="${BUILD_NUMBER}"

echo "===== Android Build Finished ====="

ls -lh build/app/outputs/flutter-apk/
ls -lh build/app/outputs/bundle/release/
```

这里 `BUILD_NAME` 是版本名称，例如 `1.0.0`；`BUILD_NUMBER` 是每次构建递增的版本号。

### Docker 执行命令

后续 Jenkins 将执行类似下面的命令：

```bash
docker run --rm \
  -v "$WORKSPACE:/workspace" \
  -v "$ANDROID_KEYSTORE_FILE:/run/secrets/upload.jks:ro" \
  -w /workspace \
  -e BUILD_NAME=1.0.0 \
  -e BUILD_NUMBER=100 \
  -e ANDROID_KEYSTORE_PATH=/run/secrets/upload.jks \
  -e ANDROID_STORE_PASSWORD \
  -e ANDROID_KEY_ALIAS \
  -e ANDROID_KEY_PASSWORD \
  flutter-android-ci:latest \
  bash ci/android-build.sh
```

注意：`-e ANDROID_STORE_PASSWORD` 这种写法会从宿主 Agent 的环境变量读取，不需要把密码写在命令中。

这里还有一个实际问题：

Docker Desktop 必须允许访问 Agent 工作目录及签名文件所在目录。默认情况下，用户目录通常可共享，但如果更改了 Docker 文件共享配置，需要检查路径是否可访问。

---

## 九、第七步：编写 iOS 自动构建脚本

创建：

`ci/ios-build.sh`

这部分由 Mac 原生 Agent 执行，不进入 Linux Docker。

```bash

#!/usr/bin/env bash
set -euo pipefail

cd "$WORKSPACE"

echo "===== iOS Build Start ====="

flutter --version
xcodebuild -version

flutter pub get

flutter analyze
flutter test

# 临时 Keychain
KEYCHAIN_PATH="$HOME/Library/Keychains/ci-${BUILD_NUMBER}.keychain-db"

security create-keychain \
  -p "$CI_KEYCHAIN_PASSWORD" \
  "$KEYCHAIN_PATH"

security set-keychain-settings \
  -lut 21600 "$KEYCHAIN_PATH"

security unlock-keychain \
  -p "$CI_KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"

# 导入 Apple Distribution 证书
security import "$IOS_P12_FILE" \
  -k "$KEYCHAIN_PATH" \
  -P "$IOS_P12_PASSWORD" \
  -T /usr/bin/codesign

security set-key-partition-list \
  -S apple-tool:,apple: \
  -s -k "$CI_KEYCHAIN_PASSWORD" \
  "$KEYCHAIN_PATH"

# 配置临时 Keychain
security list-keychains \
  -d user -s "$KEYCHAIN_PATH" \
  "$HOME/Library/Keychains/login.keychain-db"

# 安装 Provisioning Profile
PROFILE_PLIST="$TMPDIR/ci-profile-${BUILD_NUMBER}.plist"

security cms -D \
  -i "$IOS_PROFILE_FILE" \
  > "$PROFILE_PLIST"

PROFILE_UUID=$(
  /usr/libexec/PlistBuddy \
    -c "Print UUID" "$PROFILE_PLIST"
)

mkdir -p "$HOME/Library/MobileDevice/Provisioning Profiles"

cp "$IOS_PROFILE_FILE" \
  "$HOME/Library/MobileDevice/Provisioning Profiles/${PROFILE_UUID}.mobileprovision"

# 编译并导出 IPA
flutter build ipa \
  --release \
  --build-name="$BUILD_NAME" \
  --build-number="$BUILD_NUMBER" \
  --export-options-plist=ios/ExportOptions.plist

echo "===== iOS Build Finished ====="

ls -lh build/ios/ipa/
```

这里有几个注意事项：

1. Jenkins Agent 必须有访问 macOS Keychain 的权限。
2. 证书和 Profile 必须匹配 Bundle ID、Team ID。
3. Xcode 工程中的签名设置必须与 ExportOptions.plist 一致。
4. 如果项目包含多个 iOS Extension，需要配置相应签名文件。
5. 正式项目需要在脚本的退出清理阶段删除临时 Keychain 和临时 Profile。

建议把 iOS 签名脚本进一步包装成 `try/finally` 清理机制，避免构建失败时遗留临时证书。

---

## 十、第八步：配置 Jenkins 凭据

进入：

`Manage Jenkins → Credentials → System → Global credentials`

创建以下凭据。

| Credential ID | 类型 | 内容 |
|--------|--------|--------|
| `android-keystore` | Secret file | upload-keystore.jks |
| `android-store-password` | Secret text | Keystore 密码 |
| `android-key-alias` | Secret text | upload |
| `android-key-password` | Secret text | Key 密码 |
| `ios-p12` | Secret file | Apple Distribution.p12 |
| `ios-p12-password` | Secret text | P12 密码 |
| `ios-profile` | Secret file | Provisioning Profile |
| `ios-keychain-password` | Secret text | 临时 Keychain 密码 |
| `asc-api-key` | Secret file | AuthKey\_xxx.p8 |
| `asc-key-id` | Secret text | API Key ID |
| `asc-issuer-id` | Secret text | Issuer ID |
| `google-play-json` | Secret file | Google Play 服务账号 JSON |

这些凭据由 Jenkins 安全管理，Pipeline 执行时才注入。

### Apple 侧准备

在 Apple Developer 后台：

1. 注册 App ID。
2. 创建 Distribution Certificate。
3. 创建 App Store Provisioning Profile。
4. 导出 P12。
5. 在 App Store Connect 创建 API Key。
6. 下载 `.p8` 私钥。
7. 记录 Key ID 和 Issuer ID。

官方入口：

- [Apple Developer Account](https://developer.apple.com/account/?utm_source=chatgpt.com)
- [App Store Connect](https://appstoreconnect.apple.com/?utm_source=chatgpt.com)

### Google Play 侧准备

1. 创建 Google Cloud 项目。
2. 启用 Google Play Android Developer API。
3. 创建服务账号。
4. 下载 JSON 密钥。
5. 在 Google Play Console 中授权该服务账号。
6. 赋予对应应用的发布权限。

注意：Google Play 服务账号需要在 Play Console 中获得相应权限，仅创建 Google Cloud 服务账号是不够的。

---

## 十一、第九步：自动上传 iOS TestFlight

我们先不依赖 Fastlane，直接使用 Xcode 自带的 `altool`。

创建：

`ci/upload-ios.sh`

```bash

#!/usr/bin/env bash
set -euo pipefail

IPA_PATH="$(find build/ios/ipa -name '*.ipa' -print -quit)"

if [ -z "$IPA_PATH" ]; then
  echo "IPA not found"
  exit 1
fi

echo "Uploading IPA to App Store Connect"

xcrun altool \
  --upload-app \
  --type ios \
  --file "$IPA_PATH" \
  --apiKey "$ASC_KEY_ID" \
  --apiIssuer "$ASC_ISSUER_ID"

echo "Upload completed"
```

Jenkins 会从 Credentials 中注入：

- `ASC_KEY_ID`
- `ASC_ISSUER_ID`
- `.p8` 私钥文件位置。

`altool` 会使用 Xcode 配套工具完成上传。

Flutter 官方目前也提供了这种上传方式。\[[Build and release an iOS app](https://docs.flutter.dev/deployment/ios?utm_source=chatgpt.com); [Upload builds - Manage builds - App Store Connect - Help](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds?utm_source=chatgpt.com)\]

上传成功不代表 TestFlight 立即可用，Apple 还需要处理构建文件，之后才能分发给测试人员。

---

## 十二、第十步：自动上传 Android Google Play

这里采用 Google Play Developer API，而不是 Fastlane。

创建：

`ci/publish-google-play.py`

先安装 Python 依赖：

```bash
pip3 install \
  google-api-python-client \
  google-auth
```

脚本：

```python

import argparse
import os

from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload

def publish(aab, package_name, track, credentials_file):
    scopes = [
        "https://www.googleapis.com/auth/androidpublisher"
    ]

    credentials = service_account.Credentials.from_service_account_file(
        credentials_file,
        scopes=scopes
    )

    service = build(
        "androidpublisher",
        "v3",
        credentials=credentials
    )

    # 创建编辑事务
    edit = service.edits().insert(
        packageName=package_name,
        body={}
    ).execute()

    edit_id = edit["id"]

    # 上传 AAB
    bundle = service.edits().bundles().upload(
        packageName=package_name,
        editId=edit_id,
        media_body=MediaFileUpload(
            aab,
            mimetype="application/octet-stream",
            resumable=True
        )
    ).execute()

    version_code = bundle["versionCode"]

    print("Uploaded version:", version_code)

    # 更新发布轨道
    service.edits().tracks().update(
        packageName=package_name,
        editId=edit_id,
        track=track,
        body={
            "releases": [
                {
                    "name": os.environ.get(
                        "BUILD_NAME", "CI Release"
                    ),
                    "versionCodes": [version_code],
                    "status": "completed"
                }
            ]
        }
    ).execute()

    # 提交编辑
    service.edits().commit(
        packageName=package_name,
        editId=edit_id
    ).execute()

    print("Google Play upload completed")

if __name__ == "__main__":
    parser = argparse.ArgumentParser()

    parser.add_argument("--aab", required=True)
    parser.add_argument("--package", required=True)
    parser.add_argument("--track", default="internal")
    parser.add_argument("--credentials", required=True)

    args = parser.parse_args()

    publish(
        args.aab,
        args.package,
        args.track,
        args.credentials
    )
```

执行测试轨道发布：

```bash
python3 ci/publish-google-play.py \
  --aab build/app/outputs/bundle/release/app.aab \
  --package com.example.my_flutter_app \
  --track internal \
  --credentials /path/to/google-play.json
```

这里的 `internal` 是 Google Play 内部测试轨道。

注意：

- 这是首次上传新版本的流程。
- 如果需要发布到 production，可以将轨道参数改为 `production`。
- 首次发布前需要在 Play Console 完成应用初始化和必要配置。
- 不同应用的审核、测试要求可能不同。

---

## 十三、第十一步：编写完整 Jenkinsfile

这是把前面所有配置串联起来的核心。

项目根目录创建：

`Jenkinsfile`

这个流水线实现：

1. 获取 Git 代码。
2. 检查 Android 环境。
3. 构建 Android APK/AAB。
4. 构建 iOS IPA。
5. 自动归档构建产物。
6. Tag 版本自动上传 Google Play 内部测试轨道。
7. Tag 版本自动上传 TestFlight。
8. 人工审批后允许进入正式发布流程。

```groovy

pipeline {
    agent {
        label 'mac-ci'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(
            logRotator(
                numToKeepStr: '30',
                artifactNumToKeepStr: '15'
            )
        )
        timeout(time: 90, unit: 'MINUTES')
    }

    parameters {
        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Flutter app version'
        )
    }

    environment {
        ANDROID_IMAGE = 'flutter-android-ci:latest'
        ANDROID_PACKAGE = 'com.example.my_flutter_app'
        APPLE_TEAM_ID = 'YOUR_TEAM_ID'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "Commit:"
                    git rev-parse HEAD

                    echo "Flutter project:"
                    ls -la
                '''
            }
        }

        stage('Android Build') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'android-keystore',
                        variable: 'ANDROID_KEYSTORE_FILE'
                    ),
                    string(
                        credentialsId: 'android-store-password',
                        variable: 'ANDROID_STORE_PASSWORD'
                    ),
                    string(
                        credentialsId: 'android-key-alias',
                        variable: 'ANDROID_KEY_ALIAS'
                    ),
                    string(
                        credentialsId: 'android-key-password',
                        variable: 'ANDROID_KEY_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker run --rm \
                          -v "$WORKSPACE:/workspace" \
                          -v "$ANDROID_KEYSTORE_FILE:/run/secrets/upload.jks:ro" \
                          -w /workspace \
                          -e BUILD_NAME="$APP_VERSION" \
                          -e BUILD_NUMBER="$BUILD_NUMBER" \
                          -e ANDROID_KEYSTORE_PATH=/run/secrets/upload.jks \
                          -e ANDROID_STORE_PASSWORD \
                          -e ANDROID_KEY_ALIAS \
                          -e ANDROID_KEY_PASSWORD \
                          "$ANDROID_IMAGE" \
                          bash ci/android-build.sh
                    '''
                }
            }
        }

        stage('iOS Build') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'ios-p12',
                        variable: 'IOS_P12_FILE'
                    ),
                    string(
                        credentialsId: 'ios-p12-password',
                        variable: 'IOS_P12_PASSWORD'
                    ),
                    file(
                        credentialsId: 'ios-profile',
                        variable: 'IOS_PROFILE_FILE'
                    ),
                    string(
                        credentialsId: 'ios-keychain-password',
                        variable: 'CI_KEYCHAIN_PASSWORD'
                    )
                ]) {
                    sh '''
                        export BUILD_NAME="$APP_VERSION"
                        export BUILD_NUMBER="$BUILD_NUMBER"

                        export IOS_P12_FILE
                        export IOS_P12_PASSWORD
                        export IOS_PROFILE_FILE
                        export CI_KEYCHAIN_PASSWORD

                        bash ci/ios-build.sh
                    '''
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: '''
                        build/app/outputs/flutter-apk/*.apk,
                        build/app/outputs/bundle/release/*.aab,
                        build/ios/ipa/*.ipa
                    ''',
                    allowEmptyArchive: false,
                    fingerprint: true
                )
            }
        }

        stage('Upload Google Play Internal') {
            when {
                buildingTag()
            }

            steps {
                withCredentials([
                    file(
                        credentialsId: 'google-play-json',
                        variable: 'GOOGLE_PLAY_JSON'
                    )
                ]) {
                    sh '''
                        python3 ci/publish-google-play.py \
                          --aab build/app/outputs/bundle/release/app.aab \
                          --package "$ANDROID_PACKAGE" \
                          --track internal \
                          --credentials "$GOOGLE_PLAY_JSON"
                    '''
                }
            }
        }

        stage('Upload TestFlight') {
            when {
                buildingTag()
            }

            steps {
                withCredentials([
                    file(
                        credentialsId: 'asc-api-key',
                        variable: 'ASC_API_KEY_FILE'
                    ),
                    string(
                        credentialsId: 'asc-key-id',
                        variable: 'ASC_KEY_ID'
                    ),
                    string(
                        credentialsId: 'asc-issuer-id',
                        variable: 'ASC_ISSUER_ID'
                    )
                ]) {
                    sh '''
                        export ASC_API_KEY_FILE
                        export ASC_KEY_ID
                        export ASC_ISSUER_ID

                        bash ci/upload-ios.sh
                    '''
                }
            }
        }

        stage('Production Approval') {
            when {
                buildingTag()
            }

            steps {
                timeout(time: 24, unit: 'HOURS') {
                    input(
                        message: 'Approve production release?',
                        ok: 'Approve Release'
                    )
                }

                echo 'Production release approved.'
            }
        }
    }

    post {
        always {
            echo 'Flutter CI/CD completed.'

            cleanWs(
                deleteDirs: true,
                notFailBuild: true
            )
        }

        success {
            echo 'Build and publishing pipeline succeeded.'
        }

        failure {
            echo 'Build or publishing failed.'
        }
    }
}
```

这里有两个必须补上的细节：

**第一：iOS API 私钥安装。**

`upload-ios.sh` 应在执行 `altool` 前，将 Jenkins 注入的 `.p8` 文件复制到 Xcode 工具默认识别的位置：

```bash
mkdir -p "$HOME/.appstoreconnect/private_keys"

cp "$ASC_API_KEY_FILE" \
  "$HOME/.appstoreconnect/private_keys/AuthKey_${ASC_KEY_ID}.p8"
```

**第二：iOS 签名清理。**

生产版本的 `ios-build.sh` 应在成功和失败时都删除临时 Keychain、Provisioning Profile，并恢复原来的 Keychain 设置。上面的脚本是构建核心示例，部署前应加入 `trap` 清理逻辑。

### Jenkins Pipeline 创建方式

进入：

`New Item → Pipeline`

配置：

| 配置项 | 内容 |
|--------|--------|
| Name | Flutter-Release |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | 你的 Flutter Git 仓库 |
| Script Path | Jenkinsfile |

正式项目建议使用 Multibranch Pipeline，并启用 Git Tag 发现，这样 `buildingTag()` 才能正确识别版本 Tag。

---

## 十四、第十二步：配置正式发布审批

上面的 Pipeline 已经有一个审批节点，但还需要真正连接正式发布操作。

建议采用下面的发布策略：

| Git 事件 | Android | iOS |
|--------|--------|--------|
| PR | 代码检查、测试 | 代码检查、测试 |
| Push develop | 构建测试包 | 构建测试包 |
| Tag `v1.0.0` | 上传内部测试 | 上传 TestFlight |
| 人工批准 | 发布 Google Play Production | 提交 App Store 审核 |
| 商店审核通过 | 正式发布 | 正式发布 |

这里有一个重要区别：

- Google Play 可以通过 Developer API 自动更新发布轨道。
- Apple 可以自动上传 IPA 到 App Store Connect。
- Apple App Store 的审核结果不能通过 Jenkins 保证，审核通过和最终上线仍受 Apple 流程控制。

Apple 官方支持通过 Transporter、Xcode 或 `altool` 上传构建产物。\[[Upload builds - Manage builds - App Store Connect - Help](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds?utm_source=chatgpt.com); [Apps](https://developer.apple.com/documentation/appstoreconnectapi/apps?utm_source=chatgpt.com)\]

### Google Play Production 发布的补充

内部测试版本上传后，如果需要自动提升同一版本到 Production，不应该重新上传同一个 AAB。

应该：

1. 创建新的 Google Play Edit。
2. 读取已经上传的 versionCode。
3. 更新 Production Track。
4. 提交 Edit。

因此，需要在前面的 Python 脚本增加一个 `--existing-version-code` 模式，让正式发布阶段只更新轨道，不重复上传 AAB。

这样可以实现：

```text
Tag
  |
  v
Google Play Internal
  |
  v
人工审批
  |
  v
Google Play Production
```

App Store 这边则可以把自动提交审核作为后续扩展，不建议第一次搭建就把所有商店元数据、隐私合规和审核提交都自动化。

---

## 十五、第十三步：完善自动发布脚本

为了让流水线真正可以长期运行，还需要处理 Python 依赖、上传凭据和版本号。

### 1\. Google Play Python 依赖

创建 `ci/requirements.txt`：

```text
google-api-python-client
google-auth
```

在 Mac 上创建独立虚拟环境：

```bash
python3 -m venv ~/.cache/flutter-cicd/google-play

~/.cache/flutter-cicd/google-play/bin/pip \
  install -r ci/requirements.txt
```

然后将 Jenkinsfile 中的：

```bash
python3 ci/publish-google-play.py
```

改成：

```bash
~/.cache/flutter-cicd/google-play/bin/python \
  ci/publish-google-play.py
```

这样不会依赖系统 Python 的全局包。

另外，把 Python 上传脚本中的：

```python
version_code = bundle["versionCode"]
```

改成：

```python
version_code = str(bundle["versionCode"])
```

确保传给 Google Play Track API 的版本号格式正确。

### 2\. iOS 上传脚本完善

最终版 `ci/upload-ios.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

KEY_DIR="$HOME/.appstoreconnect/private_keys"

mkdir -p "$KEY_DIR"

cp "$ASC_API_KEY_FILE" \
  "$KEY_DIR/AuthKey_${ASC_KEY_ID}.p8"

IPA_PATH=$(find build/ios/ipa \
  -name '*.ipa' -print -quit)

if [[ ! -f "$IPA_PATH" ]]; then
  echo "IPA not found"
  exit 1
fi

xcrun altool \
  --upload-app \
  --type ios \
  --file "$IPA_PATH" \
  --apiKey "$ASC_KEY_ID" \
  --apiIssuer "$ASC_ISSUER_ID"

echo "TestFlight upload completed"
```

Apple 官方目前仍提供 `altool` 上传方式。\[[Upload builds - Manage builds - App Store Connect - Help](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds?utm_source=chatgpt.com); [Build and release an iOS app](https://docs.flutter.dev/deployment/ios?utm_source=chatgpt.com)\]

---

## 十六、第十四步：配置 Git 自动触发 Jenkins

现在 Jenkins 已经能够构建项目，但还需要让 Git 代码提交自动触发流水线。

以 GitHub 为例：

### 1\. 配置 Webhook

进入 GitHub 仓库：

`Settings → Webhooks → Add webhook`

填写：

| 项目 | 内容 |
|--------|--------|
| Payload URL | Jenkins 可访问的公网 HTTPS 地址 + `/github-webhook/` |
| Content type | `application/json` |
| Events | Push、Pull Request |
| Active | 勾选 |

注意：`localhost:8080` 不能直接作为 GitHub Webhook 的回调地址。

如果 Jenkins 只运行在 Mac 本地，需要通过安全的反向代理或受控的网络接入方案让 GitHub 能访问它。不要直接把 Jenkins 管理端口无保护地暴露到公网。

### 2\. Git 分支与 Tag

日常开发：

```bash
git add .
git commit -m "feat: add new feature"
git push origin develop
```

正式版本：

```bash
git checkout main

git pull origin main

git tag v1.0.0

git push origin v1.0.0
```

Jenkins 检测到 Tag 后：

```text
v1.0.0
   |
   v
构建 Android
   |
   v
构建 iOS
   |
   v
上传 Google Play Internal
   |
   v
上传 TestFlight
   |
   v
等待正式发布审批
```

---

## 十七、第十五步：让 Jenkins Agent 开机自动启动

前面使用终端启动 Agent：

```bash
java -jar agent.jar ...
```

但终端关闭后，Agent 可能停止。

实际使用建议配置 macOS LaunchAgent。

创建：

`~/Library/LaunchAgents/com.flutter.jenkins-agent.plist`

示例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.flutter.jenkins-agent</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/java</string>
        <string>-jar</string>
        <string>/Users/YOUR_USER/jenkins-agent/agent.jar</string>
        <string>-url</string>
        <string>http://127.0.0.1:8080/</string>
        <string>-secret</string>
        <string>YOUR_AGENT_SECRET</string>
        <string>-name</string>
        <string>mac-ios</string>
        <string>-webSocket</string>
        <string>-workDir</string>
        <string>/Users/YOUR_USER/jenkins-agent</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/Users/YOUR_USER/jenkins-agent/agent.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USER/jenkins-agent/agent-error.log</string>
</dict>
</plist>
```

将用户名和 Secret 替换成实际值。

加载：

```bash
launchctl bootstrap \
  gui/$(id -u) \
  ~/Library/LaunchAgents/com.flutter.jenkins-agent.plist
```

查看状态：

```bash
launchctl list | grep flutter.jenkins-agent
```

注意：这个方案要求用户登录会话已经启动，而且 Jenkins Controller 已经启动。生产使用时还应处理 Controller 未启动时 Agent 的重连和启动顺序。不要将包含 Secret 的 plist 提交到 Git。

---

## 十八、最终验证：完整流水线测试

不要第一次就使用正式版本发布，建议按照以下顺序验证。

**第一阶段：基础设施**

/ 已完成 %

然后按照顺序测试：

| 测试阶段 | 预期结果 |
|--------|--------|
| Git Push | Jenkins 自动触发 |
| Flutter Analyze | 无阻断错误 |
| Flutter Test | 测试通过 |
| Android Build | APK、AAB 生成 |
| iOS Build | IPA 生成 |
| Android 签名 | 签名验证通过 |
| iOS 签名 | IPA 签名正确 |
| Google Play Internal | 测试版本上传成功 |
| TestFlight | 构建进入 Apple 处理流程 |
| Google Production | 审批后更新正式轨道 |
| App Store | 提交审核，审核通过后发布 |

### 两个正式发布环节还需要补充

**1\. Google Play Production**

上面的 Python 上传脚本需要增加 `--existing-version-code` 参数，正式发布时复用已经上传的版本号，只更新 Production Track，避免重复上传 AAB。

可以在现有脚本中加入：

```python
if args.existing_version_code:
    version_code = str(args.existing_version_code)
else:
    # 执行原来的 AAB 上传
    version_code = str(bundle["versionCode"])

with open(
    "build/google-play-version-code.txt",
    "w"
) as f:
    f.write(version_code)
```

并在参数区增加：

```python
parser.add_argument(
    "--existing-version-code"
)
```

然后在 Jenkins 的审批阶段之后，调用：

```bash
python ci/publish-google-play.py \
  --existing-version-code \
  "$(cat build/google-play-version-code.txt)" \
  --package "$ANDROID_PACKAGE" \
  --track production \
  --credentials "$GOOGLE_PLAY_JSON"
```

同时让 Python 脚本在存在 `existing-version-code` 时跳过 AAB 上传，只创建 Edit、更新 Track 并提交。

**2\. App Store 正式发布**

当前方案会自动上传 TestFlight，但不会自动完成所有 App Store 提审操作。

后续可以继续接入 App Store Connect API，实现版本信息关联、审核提交和发布控制。不过首次发布、隐私信息、出口合规、审核材料等仍需要人工准备，Apple 最终审核也不能由 Jenkins 控制。

---

## 十九、最终项目目录

完成后，你的 Flutter 项目建议保持以下结构：

```text
my_flutter_app/
│
├── android/
│   └── app/
│       └── build.gradle.kts
│
├── ios/
│   ├── Runner.xcodeproj/
│   └── ExportOptions.plist
│
├── lib/
├── test/
│
├── ci/
│   ├── android-build.sh
│   ├── ios-build.sh
│   ├── upload-ios.sh
│   ├── publish-google-play.py
│   └── requirements.txt
│
├── Jenkinsfile
├── pubspec.yaml
├── pubspec.lock
└── .gitignore
```

`.gitignore` 至少增加：

```gitignore
# Android signing
*.jks
*.keystore
key.properties

# Apple signing
*.p12
*.mobileprovision
*.p8

# CI secrets
.env
secrets/

# Build outputs
build/
.dart_tool/
```

注意：`ExportOptions.plist` 可以提交，但不要把证书、密码和私钥放进去。

## 二十、官方技术文档汇总

| 技术 | 官方资料 |
|--------|--------|
| Jenkins Docker | Jenkins Docker |
| Jenkins Agent | Jenkins Agents |
| Flutter Android | Android 发布 |
| Flutter iOS | iOS 发布 |
| Flutter CD | 持续交付 |
| Apple 上传 | App Store Connect 上传 |
| Google Play API | [Android Publisher API](https://developers.google.com/android-publisher?utm_source=chatgpt.com) |

---

## 二十一、我建议的实际实施顺序

这套架构涉及 Jenkins、Docker、Android SDK、Xcode、证书签名和两个应用商店的 API，不建议一次全部部署。

按照下面六个阶段实施，定位问题会容易很多：

1. **阶段 1：Jenkins + Docker**
   
   完成 Jenkins 安装、Mac Agent 连接、Android Docker 镜像。
2. **阶段 2：Android 自动构建**
   
   完成 APK/AAB 构建、Keystore 签名、产物归档。
3. **阶段 3：iOS 自动构建**
   
   完成 Xcode、证书、Profile、IPA 导出。
4. **阶段 4：双端自动测试分发**
   
   Google Play Internal + TestFlight。
5. **阶段 5：正式发布**
   
   Google Play Production + App Store 审核流程。
6. **阶段 6：生产环境完善**
   
   Agent 开机启动、缓存、构建通知、日志、失败重试、备份和权限管理。

**我的建议：先完成阶段 1～3，确保同一份 Flutter 代码可以通过 Jenkins 自动生成已签名的 Android AAB 和 iOS IPA。** 这是整个系统最核心的基础。

还有一个实际问题：你之前的 Flutter 项目可能使用了不同的 Android Gradle 配置、iOS Extension、推送 SDK 和原生插件，因此上述配置中的 Bundle ID、签名配置、Gradle 语法需要以实际项目为准，不能直接原样套用。

如果要进一步做到可以直接复制执行，我建议下一步以你的真实 Flutter 项目为基础，生成一套完整的 Jenkinsfile、Dockerfile、Android/iOS 签名脚本和发布脚本，而不是使用示例 Bundle ID。



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)