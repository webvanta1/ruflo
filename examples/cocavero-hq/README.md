# COCAVERO HQ · 本地试点

这是独立的 COCAVERO 应用层模板，不是 Ruflo 核心改动，也不是已上线的企业后台。先用一个 Codex 会话作为总部入口，按任务调用少量实际执行者；Ruflo 记录协调和记忆。只在证明有价值后再增加自动化和界面。

## 文件

- [DESIGN.md](DESIGN.md)：架构、源码核查、边界及取舍。
- [MVP.md](MVP.md)：阶段、验收和真实任务测试。
- [hq.config.json](hq.config.json)：应用层规则，不是 Ruflo 原生配置；由 HQ 指令读取，不会自动强制执行。
- [AGENTS.md.template](AGENTS.md.template)：独立工作区的 Codex 操作规则。
- [codex.config.toml.template](codex.config.toml.template)：基于 Ruflo Codex adapter 的 MCP 配置示例。
- [MISSION.md](MISSION.md)：首个试点指令及记录格式。

## 下一步：在自己的 Mac 上启动（尚未执行）

1. 打开 Terminal，运行 `node -v`、`npm -v`、`codex --version`、`git --version`。Ruflo 的包要求 Node >=20；建议使用受支持的 Node LTS。缺少工具先从官方渠道安装，暂不购买 API 或云服务。
2. 先确认你接受运行第三方 npm 包（它以你的用户权限运行）；在空的私有工作区测试。不要在工作电脑的 home 根目录或现有生产网站目录执行 init。
3. 仅获取模板；在现有路径冲突时停止，不覆盖。以下示例不需要下载整个 Git 历史：

```bash
git clone --depth 1 --single-branch --branch cocavero-development \
  https://github.com/webvanta1/ruflo.git ~/ruflo-cocavero-source
mkdir -m 700 ~/cocavero-hq
cp ~/ruflo-cocavero-source/examples/cocavero-hq/hq.config.json ~/cocavero-hq/
cp ~/ruflo-cocavero-source/examples/cocavero-hq/AGENTS.md.template ~/cocavero-hq/AGENTS.md
cp ~/ruflo-cocavero-source/examples/cocavero-hq/MISSION.md ~/cocavero-hq/
cd ~/cocavero-hq
mkdir -m 700 .codex runs
cp ~/ruflo-cocavero-source/examples/cocavero-hq/codex.config.toml.template .codex/config.toml
```

每条命令成功后再继续；任一目标目录已经存在，不重复执行，先检查。独立工作区不需要推到 GitHub。此 Fork 是公开的，不能上传经营资料、客户信息、凭据、实际报价或私有日志。

4. 在 macOS 终端检查锁定版本发布元数据（只查询，不运行）：

```bash
npm view ruflo@3.88.5 version engines dist.integrity
```

版本及完整性符合预期、完成包及依赖审查后，才运行 `npx ruflo@3.88.5 --version` 和 `npx ruflo@3.88.5 doctor`（不加 --fix）。当前 Git 源码版本为 3.88.5，npm 的实际发布状态/完整性尚未实测；查不到就停，不自动切 latest。此路径使用 npm 上游包，Fork 提供应用层模板，不假装运行 Fork 的自定义构建。
5. 如 Codex CLI 尚未登录，使用 Codex 官方登录流程，优先已有 ChatGPT 订阅身份；不提交 API Key，不自动开启超额购买。确认 Codex 当前支持项目级 .codex/config.toml 并且信任的目录仅为新建试点目录；检查 `codex mcp list`，留意此前已配置的同名 server，勿覆盖。如果项目级配置无法加载，先停，确认版本和配置，不盲目修改全局配置。MCP 启动可能下载依赖；由你批准后打开 `codex`，检查实际工具列表和当前权限。
6. 先按 MISSION.md 的离线数据任务验证 HQ、真实执行证据、审核和重启记忆。没有合法模型会话或 MCP 不可用，就标记 blocked，使用本地文件做记录，不假报完成。确认运行成本和权限后才试真实市场研究。

没有要求现在安装任何依赖、调用 API 或连接第三方服务。旧系统暂时保留，不启用重叠的定时任务。
