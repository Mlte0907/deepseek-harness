# DeepSeek Harness Linux 桌面端（自用对齐方案）

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）的 **Linux 桌面端对齐附加层**（`dsh-linux-desktop`）。让 Linux 桌面端与官方 Windows / macOS 版**行为一致**：官方发布新版 → 自动产出 Linux 包 → 本机弹出与官方同款的升级提示 → 点「升级」原地更新（AppImage 二进制替换 + 自动重启，**全程无本地编译**）。

本仓库**不是** DeepSeek Harness 本体，也**不改动上游代码**；它提供：① 一个可干净 `git apply` 的 **Linux 支持补丁**；② 一个跑在你自己 GitHub fork 上的**自动构建 + 发布 + 软件源**流水线。上游为 MIT，fork 即可。

文档主体语言为中文；结构与措辞参照官方仓库的写法。

## 开发者预览

DeepSeek Harness 处于 _开发者预览_ 阶段，正在快速迭代。**未来将出现破坏兼容性的变更。** 本对齐方案跟随上游 `dsh-v*` 版本号，上游发新版后自动重建，但不对上游 API/格式的破坏性变化负责。

运行本项目前，请阅读上游[安全说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)。本方案不改变上游的安全姿态；尤其注意默认权限、网络可达性与 `$DSH_HOME` 凭证存放（见[已知限制与说明](#已知限制与说明)）。

## 这是什么

官方桌面的更新机制是 `electron-updater`（`checkForUpdates → 提示 → downloadUpdate → quitAndInstall`）。**AppImage 是 electron-updater 原生支持的更新格式**（下载→替换→重启）。唯一缺口是：官方更新源只有 mac / win 产物，没有 Linux 包。

本方案用一个 **GitHub fork 上的定时流水线**，把官方每个 `dsh-v*` tag（dsh 与桌面版共用版本号体系）自动转成 Linux **AppImage + deb + rpm**，并发布到 fork 的 Releases 作为本机客户端的更新源；可选地再把 deb/rpm 聚合成**带 GPG 签名的 APT 源 / DNF 源**，托管在 fork 的 GitHub Pages。会话、设置、凭证都在 `$DSH_HOME`，**升级不触碰**。

```text
官方 dsh-v0.2.x tag ──(每 4 小时盯梢)──▶ fork Actions 自动构建（应用 Linux 补丁 + 官方构建）──▶ fork releases（更新源 + 分发下载）
                                                                                                            │
本机 Linux AppImage ◀──── electron-updater 检查/提示/下载替换/重启 ◀───────────────────────────────────────┘
                                                                                                            │
本机 apt / dnf 系统包 ◀──── 可选：APT/DNF 软件源发布到 GitHub Pages（GPG 签名）◀────────────────────────────┘
```

## 与官方 Windows / macOS 的一致性

「行为一致」具体落在以下几点（不改上游语义，只补 Linux）：

- **同一版本号**：Linux 包版本取自上游 `dsh-v*` tag，与官方桌面版完全一致；semver 升级判断正确。
- **同一更新体验**：`checkForUpdates → 提示 → downloadUpdate → quitAndInstall`；AppImage 原地替换 + 自动重启；同款更新对话框。
- **同一更新通道**：同时发布 `nightly-linux.yml` 与 `stable-linux.yml`（内容相同，同一构建），设置里切 stable/nightly 都能收到升级；AppImage 增量块图（`blockMapSize`）已内嵌。
- **同一数据位置**：数据在 `$DSH_HOME`（默认 `~/.dsh`）；升级、重装不丢数据，与 Win/Mac 行为一致。
- **同一品牌**：构建走 `build:official`，界面显示官方 "DeepSeek Harness" 名称与图标；可执行名 `DeepSeek Harness`，包名 `deepseek-harness`；`dsh://` 协议与应用菜单注册。

## 功能

- **自动跟随官方**：`schedule: cron '17 */4 * * *'` 每 4 小时检查上游 `dsh-v*`；若 fork 尚无对应 release 则构建；已发布则跳过（可用 `force` 强制重建覆盖）。
- **三种安装器 + 两种升级路径**：
  - **AppImage**：免安装，**应用内点升级**；
  - **deb**：`sudo apt install ./xxx.deb`，包管理器升级 / 软件源；
  - **rpm**：`sudo dnf install ./xxx.rpm`，包管理器升级 / 软件源。
- **软件源（进阶，可选）**：GPG 签名 APT 源 + createrepo_c DNF 源 + 接入说明落地页，发布到 `https://<你>.github.io/<fork>/`；一条 `sudo apt upgrade` / `sudo dnf upgrade` 升级。不配置密钥时**优雅跳过**，不影响 release 下载。
- **纯 CI 构建，本地零编译**：所有打包在 GitHub Actions 的 ubuntu-latest 上进行；安装/升级时不下载源码、不本地构建。
- **可自选格式**：手动触发时 `formats` 可选 `AppImage,deb,rpm` / `AppImage,deb` / `AppImage` / `deb` / `rpm`（定时构建恒为 `AppImage,deb,rpm`；rpm 始终由 prepackaged 二遍产出）。

## 前置条件

- 一个 **GitHub 账号**，能 fork 公开仓库，并启用 Actions 与 GitHub Pages；本机/流水线 `gh` 或 `git` 已登录（token 需 `repo` + `workflow` + `pages`）。
- 流水线自身**不需要你本地装 Node/pnpm**（CI 里 `corepack enable` + `pnpm install`）；本地手动构建才需要 `Node ^24.22.3 || >=26.13.1` + `pnpm 11`。
- 安装包构建机为 **x64**（ubuntu-latest）。arm64 需自备 arm runner / 目标，见[已知限制与说明](#已知限制与说明)。
- 运行应用：首次启动需 `DEEPSEEK_API_KEY` 或登录官方账号；Linux 构建运行时若平台包缺失会跳过 Landlock，其余功能不受影响。

## 快速上手

> 以下 `<你>` 换成你的 GitHub 用户名/组织名。上游仓库 `deepseek-ai/deepseek-harness`（MIT）。

### 1. Fork 官方仓库

在 GitHub 上 fork `deepseek-ai/deepseek-harness`。

### 2. 提交两个文件到 fork 默认分支

```sh
git clone https://github.com/<你>/deepseek-harness.git
cd deepseek-harness

# 补丁放到 .github/desktop-linux.patch（workflow 按此路径读取）
cp /path/to/dsh-linux-desktop/patches/dsh-linux-desktop-support.patch .github/desktop-linux.patch
# workflow 放到 .github/workflows/linux-desktop.yml
mkdir -p .github/workflows
cp /path/to/dsh-linux-desktop/linux-desktop.yml .github/workflows/linux-desktop.yml

git add .github/desktop-linux.patch .github/workflows/linux-desktop.yml
git commit -m "Linux desktop: self-host build pipeline"
git push
```

补丁已用 `git apply --check` 对上游 master 验证**可干净应用**；上游后续提交若移动了这些文件，workflow 会在 `git apply` 处报错，届时按报错重做补丁。

### 3. 触发首次构建

GitHub → 你的 fork → **Actions** → **linux-desktop** → *Run workflow*（`force` 可留空）。约 40–70 分钟（ubuntu-latest，16GB 满足构建的 8GiB old-space 门禁）。

成功后 fork 的 **Releases** 出现 `dsh-v<版本>`，三种包常驻，并同时带更新元数据：

```text
deepseek-harness-<版本>-linux-x86_64-unsigned.AppImage   # 免安装，应用内点升级（blockMapSize 内嵌，增量升级）
deepseek-harness-<版本>-linux-amd64-unsigned.deb          # Debian/Ubuntu 安装器
deepseek-harness-<版本>-linux-x86_64.rpm                  # Fedora/openSUSE 安装器
nightly-linux.yml  stable-linux.yml                       # electron-updater 双通道元数据
```

## 安装到本机

> 给新手的完整"一行一行复制"版本见对话交付；这里给官方式概要。版本号 `<版本>` 取自 Release tag，如 `0.2.3-alpha.3`；若已有更新版本，用最新文件名/版本号即可。**系统级 vs 用户级**见[安装级别](#安装级别系统级-vs-用户级)。

### AppImage（纯用户级，免安装）

```sh
mkdir -p ~/Applications
wget -O ~/Applications/deepseek-harness.AppImage "<Releases 里的 AppImage 下载链接>"
chmod +x ~/Applications/deepseek-harness.AppImage
~/Applications/deepseek-harness.AppImage
```

也可直接到 Releases 页面下载、`chmod +x` 后运行。升级点应用内「升级」。**不安装到系统**，不写 `/opt`、不写菜单，删文件即卸载。较新 Ubuntu 若报 FUSE 错误：`sudo apt install libfuse2`（或 `libfuse2t64`）。可选把它放进应用菜单（只是快捷方式，非打包步骤）：

```sh
mkdir -p ~/Applications ~/.local/share/applications
mv ~/Applications/deepseek-harness.AppImage ~/Applications/DeepSeek-Harness.AppImage
cat > ~/.local/share/applications/deepseek-harness.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=DeepSeek Harness
Exec=/home/你的用户名/Applications/DeepSeek-Harness.AppImage
Terminal=false
Categories=Development;
MimeType=x-scheme-handler/dsh;
EOF
update-desktop-database ~/.local/share/applications
```

升级原地替换同名文件，`.desktop` 入口无需更新。

### 系统级安装：直接用安装包（不加软件源）

```sh
# Debian / Ubuntu 系（从 Release 下载后一条命令；系统级 + sudo）
sudo apt install ./deepseek-harness-<版本>-linux-amd64-unsigned.deb
# Fedora / openSUSE 系
sudo dnf install ./deepseek-harness-<版本>-linux-x86_64.rpm
```

deb 安装器自动写入应用菜单图标与 `dsh://` 注册；卸载走包管理器。**构建只在 CI 里发生；安装时永远不需要下源码、不本地构建。** 不建议同时装 AppImage 与 deb/rpm（各占一份入口，但共用同一 `$DSH_HOME`）。

## 进阶：APT / DNF 软件源（`sudo apt upgrade` 自动升级）

在 release 下载之外，流水线还会把 deb/rpm 发布成**正经软件源**，托管在 fork 的 GitHub Pages。**可选配置**：不配 GPG 密钥时自动跳过，不影响 release。

### 一次性配置（生成并放入 Secrets）

```sh
gpg --batch --gen-key <<'EOF'
Key-Type: RSA
Key-Length: 3072
Name-Real: DeepSeek Harness Linux Repo
Name-Email: dsh-repo@localhost
Expire-Date: 0
%no-protection
EOF
gpg --armor --export-secret-keys dsh-repo@localhost     # 输出全文 → GitHub Secret
```

fork → **Settings → Secrets and variables → Actions**：

| Secret | 值 |
|---|---|
| `APT_GPG_PRIVATE_KEY` | 上面导出的私钥全文（含 `BEGIN/END` 行） |
| `APT_GPG_PASSPHRASE` | 留空（`%no-protection`）或填口令 |

并确保 fork 启用 **GitHub Pages**（`build_type=workflow`）。之后每次构建自动产出 GPG 签名 APT 源 + DNF 源 + 落地页，发布到 `https://<你>.github.io/<fork>/`。

### 机器接入（每台一次）

```sh
# Debian / Ubuntu 系
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://<你>.github.io/<fork>/dsh-repo.asc | sudo gpg --dearmor -o /etc/apt/keyrings/dsh-repo.gpg
echo "deb [signed-by=/etc/apt/keyrings/dsh-repo.gpg arch=amd64] https://<你>.github.io/<fork>/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/dsh-repo.list
sudo apt update && sudo apt install deepseek-harness

# Fedora / openSUSE 系
curl -fsSL https://<你>.github.io/<fork>/rpm/deepseek-harness.repo | sudo tee /etc/yum.repos.d/deepseek-harness.repo
sudo dnf install deepseek-harness
```

### 之后升级 = 一条命令

官方发新版 → CI ≤4 小时重建 + 更新源 → `sudo apt upgrade`（或 `sudo dnf upgrade`）。或免源、下载新包再 `sudo apt install ./new.deb`。详见落地页 `https://<你>.github.io/<fork>/`。

## 工作原理

### 启动链路与软件包

1. 解析上游最新 `dsh-v*` tag（`git ls-remote` + `sort -V`，正确处理 tab 分隔）；版本号取 `TAG#dsh-v`。
2. `git fetch upstream tag <TAG> --depth 1` + `git checkout <TAG>`；`git apply .github/desktop-linux.patch`（补丁先复制到临时目录，避免切 tag 丢失）。
3. `corepack enable && pnpm install --frozen-lockfile`；`pnpm run build:official --serial`（Host + Client + Web）。
4. **主打包** `pnpm --dir apps/desktop run package:linux:x64 --unsigned --build-version <版本>`，`DSH_DESKTOP_LINUX_TARGETS=AppImage,deb`（恒剔除 rpm），`DSH_DESKTOP_LINUX_UPDATE_URL=https://github.com/<fork>/releases/latest/download`，`DSH_DESKTOP_UPDATE_CHANNEL=nightly`。
5. **rpm 第二遍**：`electron-builder --linux rpm --x64 --config electron-builder.config.mjs -c.productName=deepseek-harness --config.directories.output=<独立目录> --prepackaged <linux-unpacked> --publish never`。原因见[补丁要点](#补丁要点appsdesktop)；**输出独立目录**，避免覆盖主包的 AppImage 更新元数据；随后把 rpm 移回产物目录。
6. **更新元数据**：在 `apps/desktop/.desktop-build/targets/linux-x64/unsigned-artifacts` 探测 `latest-linux.yml` / `nightly-linux.yml`（channel 决定），**不自我复制**，产出 `nightly-linux.yml` + `stable-linux.yml`；纯 deb/rpm 无 AppImage → 跳过；应有却无 → 报错。
7. **发布** `gh release create/upload "$TAG" <资产…> --target master`，`--clobber`；资产 = `*.AppImage` + `*.AppImage.blockmap`（若有；增量块图通常已内嵌于 AppImage，`blockMapSize`）+ `nightly/stable-linux.yml` + `*.deb` + `*.rpm`。
8. **软件源**：从 `*.deb`/`*.rpm` 生成签名 APT 源 + createrepo_c DNF 源 + 落地页 → `actions/configure-pages` + `upload-pages-artifact` + `deploy-pages`。
9. `permissions: contents: write, pages: write, id-token: write`；`concurrency` 串行；`timeout-minutes: 180`。

### 补丁要点（`apps/desktop/` 内，共 19 个文件 / 771 行 diff）

- `scripts/package-target.ts` — 新增 `linux-x64` 打包目标（linux 构建机 + `--linux` selector + 官方品牌构建）。
- `scripts/desktop-build-paths.mjs` — 目标表与产物路径支持 `linux-x64`。
- `scripts/desktop-package-environment.mjs` — 新增 `localLinuxPackageEnvironment()`；校验分支接受 linux（要求 `DSH_DESKTOP_LINUX_UPDATE_URL`）。
- `scripts/desktop-toolchain-preflight.ts` — 工具链探测接受 linux。
- `scripts/electron-builder-config.mjs` — linux 更新源 `resolveLinuxUpdateConfig`；包格式 `resolveLinuxPackageTargets`（默认 AppImage，可加 deb/rpm）；免强制更新策略；`asarUnpack` 增加 Landlock 沙箱可执行文件；AppImage 图标与 deb/rpm 元数据；**`executableName: 'DeepSeek Harness'`**（Linux 从 scoped 包名派生可执行名会失败）；`homepage`；`maintainer`；rpm 无空格 `packageName` 需求 → prepackaged 绕行。
- `scripts/prepare-runtime.ts` / `prepare-cli.ts` / `prepare-dsh.ts` — Electron 与 CLI 启动器 linux 路径。
- `scripts/smoke-packaged-runtime.ts` — 打包冒烟支持 `linux-unpacked` 布局。
- `cli/dsh` — 内置 CLI 启动脚本兼容 mac/linux 两种目录布局。

（rpm 绕行：electron-builder 26 的 `linux` 选项无 `packageName` 字段；rpmbuild 拒绝 `productName` 含空格；故主打包不出 rpm，rpm 用 `--prepackaged` + `-c.productName=deepseek-harness` 单独产出。）

## 文件清单

| 文件 | 用途 |
|---|---|
| `patches/dsh-linux-desktop-support.patch` | 对官方源码的 Linux 支持（19 文件，771 行 diff；`git apply --check` 验证可干净应用；放到 fork `.github/desktop-linux.patch`） |
| `linux-desktop.yml` | fork 上的自动构建 + 发布 + 软件源 workflow（放到 `.github/workflows/linux-desktop.yml`；schedule + `workflow_dispatch`） |
| `README.md` | 本介绍 |

## 本地手动构建（不依赖 GitHub）

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git && cd deepseek-harness
git checkout dsh-v<版本>                                  # 对齐官方某个版本
git apply /path/to/dsh-linux-desktop-support.patch
corepack enable && pnpm install --frozen-lockfile
export DSH_DESKTOP_LINUX_UPDATE_URL="https://github.com/<你>/deepseek-harness/releases/latest/download"
pnpm run build:official --serial
pnpm --dir apps/desktop run package:linux:x64 --unsigned
# 产物：apps/desktop/.desktop-build/targets/linux-x64/unsigned-artifacts/*.AppImage / *.deb
# 加 rpm：DSH_DESKTOP_LINUX_TARGETS='AppImage,deb,rpm' …（rpm 由 prepackaged 二遍或本地 electron-builder --linux rpm 产出）
```

## 安装级别（系统级 vs 用户级）

- **APT/DNF 软件源 + `sudo apt install` / `sudo dnf install`：系统级**。源与公钥写 `/etc/apt/...`、`/etc/yum.repos.d/...`；程序装系统目录（electron-builder 默认如 `/opt/<名称>`）；升级需管理员。**但应用数据仍是每个用户自己的 `~/.dsh`**，不要求用 root 运行。
- **直接 `.deb`/`.rpm` + sudo：系统级**（单次，不留可自动升级的源）。
- **AppImage：纯用户级**。不要 root、不写系统、不写菜单；数据在你的 `~/.dsh`；应用内升级只需对该文件有写权限；删文件即卸载。
- 无论哪种，**数据都在用户级 `$DSH_HOME`**，不是系统共享。

## 日常体验（与官方 Win/Mac 一致）

1. 官方发布 `dsh-v0.2.y`；
2. ≤4 小时内你的 Actions 自动构建并发布同版本 Linux 包；
3. 本机按自身检查计划发现新版 → 弹官方同款更新对话框；
4. 点**升级** → AppImage 下载替换 + 自动重启；或系统包管理器/软件源升级。数据无损，无任何编译。想立刻检查：*Check for Updates…* 或重启。

## 已知限制与说明

- **x64 专用**：ubuntu-latest（x64）。arm64 需付费 arm runner 或本机出包（目标换 `linux-arm64` + arm runner）。
- **Landlock 沙箱可能缺席**：`@deepseek-ai/node-addon-system-linux-x64` 若尚未发布到 npm，运行时跳过它 → Landlock 不可用，其余功能不受影响；官方发布 linux 原生包后自动恢复。
- **Computer Use 无 Linux 驱动**：上游仅 cua-macos/cua-windows，此能力在 Linux 自然缺席。
- **`dsh` 命令行**：桌面菜单的 *Manage dsh Command…* 上游仅实现 mac/win；Linux 自用可对 AppImage 内 `runtime/cli/dsh` 建符号链接（补丁已让该脚本兼容 linux 布局）。
- **更新元数据**：AppImage 用 `nightly/stable-linux.yml`（AppImage 内嵌 blockmap，支持增量）；deb/rpm 不走应用内升级，走 `apt`/`dnf`/软件源；rpm 元数据本身不签名（`gpgcheck=0`），适合个人/小范围分发。
- **软件源安全**：APT 源 GPG 签名（`APT_GPG_PRIVATE_KEY`）；rpm `gpgcheck=0`；公钥 `dsh-repo.asc` 公开。
- **上游 tag 语义**：版本号取自 `dsh-v*` tag；`0.2.3-alpha.3` 在 apt 显示为 `0.2.3~alpha.3`（Debian 版本规范化，正常）。
- **安全**：上游默认权限 workspace-write、危险动作先问；未做安全审计；web_fetch 可达内网需自行隔离；见上游 `SAFETY.md`。

## 分发到其他渠道

三种包每次定时构建都常驻；release 即分发渠道；软件源见上。**本项目定位"自用对齐"**。若要**对外公开分发**，请注意：

- **品牌**：构建沿用官方 "DeepSeek Harness" 名称/图标；公开分发建议改名（改 `electron-builder-config.mjs` 的 `productName` 与 `appId` 环境变量），并遵守上游 MIT 保留版权声明，参阅上游 `BRAND_GUIDELINES.md`。
- **软件源**：自建 GPG 密钥，不复用他人；rpm `gpgcheck=0` 仅建议个人/小范围。
- **更新源**：`releases/latest/download` 随版本自动指向最新版，可作"最新版"入口。

## 卸载 / 回退

```sh
sudo apt remove deepseek-harness        # apt 源 / .deb
sudo dnf remove deepseek-harness        # dnf 源 / .rpm
rm ~/Applications/deepseek-harness.AppImage  # AppImage
# （apt 源还可：sudo rm /etc/apt/sources.list.d/dsh-repo.list /etc/apt/keyrings/dsh-repo.gpg；dnf：sudo rm /etc/yum.repos.d/deepseek-harness.repo）
```

应用数据 `$DSH_HOME`（默认 `~/.dsh`）保留；彻底清除再 `rm -rf ~/.dsh`。临时关闭自动跟进：fork Actions 里 disable `linux-desktop` workflow。

## 贡献与上游

本项目是对 **deepseek-ai/deepseek-harness** 的附加层；与上游相关的问题/插件/贡献请走上游渠道（GitHub Discussions、`dsh-plugin` 话题、Discord 等，见上游 README）。本补丁/流水线的问题请在本仓库提交。遵循上游 `CONTRIBUTING.md` 与 `AGENTS.md` 的开发规约。

## 引用

上游：

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

其设计见 [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)；底座 [Cordis](https://github.com/cordiverse/cordis)。

## 许可证

上游 [MIT](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE)（Copyright (c) 2026 DeepSeek）。本附加层同样以 MIT 发布；第三方依赖见上游 `THIRD_PARTY_NOTICES.md`。公开分发请保留版权声明。
