# Security Policy / 安全策略

FCL-CE 重视用户设备、账户凭据与游戏存档的安全。本文件说明Supported Versions（受支持版本）、如何私下报告漏洞，以及本项目的签名与构建可验证性现状与路线图。

## 受支持版本 / Supported Versions

本项目目前只有一个受支持版本。安全更新只针对最新版发布。

| 版本 | 是否接受安全更新 |
|---|---|
| v0.0.1（当前） | ✅ 是 |
| v1.x（历史版本） | ❌ 否，已停止维护 |

v1.0.0 至 v1.1.3 的旧版本已从仓库 Release 中全部移除，不再提供任何更新。请始终使用[最新 Release](https://github.com/yuanshen20262026-create/FCL-CE/releases/latest)。

## 报告漏洞 / Reporting a Vulnerability

**请不要通过公开 Issue 报告安全漏洞。** 公开披露可能被用于攻击现有用户。请使用以下私密渠道：

- **GitHub 私密漏洞报告（首选）**：在本仓库页面点击 **Security** 标签 → **Report a vulnerability**，提交私有安全公告（private security advisory）。该渠道只有维护者可见。
- 若上述入口不可用，可通过仓库 Issues 留一条**不含漏洞细节**的联系方式请求，我会另行提供私下沟通方式。

为便于复现与修复，一份有效报告最好包含：

1. 漏洞类型与影响（例如：凭据泄露、路径穿越、存档损坏）；
2. 复现步骤与最小的触发条件；
3. 受影响的版本（应为 v0.0.1）与设备/Android 版本；
4. 你认为的严重级别与可能的修复建议（可选）。

**响应承诺**：收到报告后 **7 个工作日内**确认并回复；确认后协调修复与披露时间，重大问题会先发布修复版本再公开细节。报告者会在修复说明中被致谢（如你希望匿名，请注明）。

## 签名与构建可验证性 / Signing & Build Verifiability

### 现状（已做到）

- **APK 已使用 v2/v3 签名**，签名证书随仓库公开：[FCL-CE-signing-cert.pem](FCL-CE-signing-cert.pem)。
- **签名证书 SHA-256 指纹**：
  ```
  b8f82162dbfd193d2c8383bda495d5d5cdbabcd00c4e9064bc59483422a8b765
  ```
  安装前可用 `apksigner verify --print-certs FCL-CE-0.0.1.apk` 或 `keytool -printcert -jarfile` 核对，指纹一致即为本项目的官方包。签名与历史版本一致，可覆盖安装、存档保留。

### 路线图（计划中，尚未实现）

以下为计划改进项，**当前尚不具备，请勿据此作出信任判断**：

- **GPG 提交签名**：为目标提交与 Release Tag 添加 GPG 签名，使代码提交来源可与发布者身份对应。当前提交尚未签名（GitHub 显示为 unverified）。
- **可重复构建（Reproducible Build）**：提供固定工具链版本的构建说明，使第三方能从源码重建出字节一致的 APK。
- **CI 构建验证**：引入 GitHub Actions，在每次提交时执行构建并把产物哈希写入 Release，便于审计分发包完整性。

在这些机制落地前，验证 APK 真伪的可靠方式仍是对照上方证书指纹与官方 Release 下载链接。

## 与隐私相关的数据处理

本项目的启动器主体与新增的模组功能均为**本地运行**，不上传游戏文件、账户凭据或模组数据到任何由本项目运营的服务器。详见[功能透明度说明](docs/TRANSPARENCY.md)。

---

*最后更新：2026-12-18（对应 v0.0.1）*
