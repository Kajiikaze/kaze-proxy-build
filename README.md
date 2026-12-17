# kaze-proxy-build
本项目为 **[T-Matrix/Refract](https://github.com/T-Matrix/Refract)** 的自动化镜像构建与发布仓库，仅用于同步上游正式发行版（Release）源码、构建多架构（`linux/amd64`、`linux/arm64`）Docker 镜像，并推送至 GitHub Container Registry（GHCR）。

> 本仓库**不**承载上游业务代码开发；关于 Refract 的功能介绍、管理面板使用说明与环境变量文档，请以上游仓库说明为准。

---

## 镜像地址与标签

镜像仓库：

```text
ghcr.io/kajiikaze/kaze-proxy-build
```

支持架构：`linux/amd64`、`linux/arm64`

### 标签策略

| 标签 | 含义 | 适用场景 |
| :--- | :--- | :--- |
| `:latest` | 始终指向最新一次成功构建的正式发行版 | 日常部署、方便直接拉取追新 |
| `:vX.Y.Z`（如 `:v2.0.0`） | 严格对应上游正式 Release 标签 | 固定生产版本、出问题时回滚到旧版本 |

---

## 自动化更新逻辑

仓库通过 GitHub Actions（`.github/workflows/`）维护两条工作流：

1. **上游同步（`sync-upstream.yaml`）**
   - **触发时间**：每天 `UTC 20:00`（北京时间次日约 `04:00`）定时检查，也支持在 Actions 页面手动触发。
   - **检测规则**：仅检查 `T-Matrix/Refract` 的最新**正式 Release**（自动排除 `draft` 与 `pre-release`），并与 `.github/refract-release` 中记录的版本号比对。
   - **同步范围**：检测到新版本时，下载对应标签源码包覆盖本地目录，**自动保留本地 `.github/` 与 `README.md`**，更新 `.github/refract-release` 后提交到 `main`，并主动派发镜像构建任务；无新版本时直接跳过。

2. **镜像构建与推送（`ghcr.yaml`）**
   - **触发方式**：由 `sync-upstream.yaml` 在同步到新版本后自动派发，或在向 `main` 推送构建相关变更、推送 `v*` 标签、手动触发时运行（单独修改 `README.md` 或 `sync-upstream.yaml` 不会触发构建）。
   - **构建输出**：基于仓库根目录 `Dockerfile` 使用 QEMU + Docker Buildx 交叉构建双架构镜像，将版本号写入 `REFRACT_VERSION` 构建参数与 OCI 标签，并推送 `:vX.Y.Z` 与 `:latest`。

---

## 拉取镜像

拉取最新正式版：

```bash
docker pull ghcr.io/kajiikaze/kaze-proxy-build:latest
```

拉取指定正式版（以 `v2.0.0` 为例）：

```bash
docker pull ghcr.io/kajiikaze/kaze-proxy-build:v2.0.0
```

在 `docker-compose.yml` 中引用示例：

```yaml
services:
  refract:
    image: ghcr.io/kajiikaze/kaze-proxy-build:latest # 或固定为 :v2.0.0
    restart: unless-stopped
    # 其余端口、环境变量与 /data 挂载配置请按需填写
```
---

## 仓库维护提醒

- 本仓库使用 **SHA-256** Git 对象格式，工作流中已通过自定义 `git init --object-format=sha256` 兼容检出。
- 除 `.github/` 与 `README.md` 外，其余目录与文件会在同步上游新 Release 时被整包覆盖，请勿在仓库中直接存放自定义部署配置。
- 上游自动同步会向 `main` 提交机器人记录，本地修改文件并推送前建议先执行 `git pull --rebase origin main`。

## 致谢与上游

- 上游项目：[T-Matrix/Refract](https://github.com/T-Matrix/Refract)