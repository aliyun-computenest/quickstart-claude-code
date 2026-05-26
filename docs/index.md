## Claude Code 简介

Claude Code 是由 Anthropic 推出的一款运行在终端中的 AI 编程智能体（Agentic Coding Tool）。它能够理解整个代码库的上下文，通过自然语言交互帮助开发者完成代码编写、调试、重构、测试等任务。Claude Code 直接集成到终端工作流中，无需额外的 IDE 插件或复杂配置，开箱即用。

### 核心特性

- **全代码库理解** — 自动索引和理解整个项目结构，无需手动指定上下文
- **多文件编辑** — 一次对话中可同时创建、修改多个文件，完成跨模块重构
- **终端命令执行** — 直接运行 Shell 命令、安装依赖、执行测试，反馈结果并自动修复
- **Git 深度集成** — 自动生成 Commit Message、创建 PR、解决合并冲突
- **安全沙箱机制** — 敏感操作需用户确认，防止误操作，保障代码安全
- **扩展工具支持** — 支持 MCP 协议接入外部工具和数据源，扩展能力边界
- **会话记忆** — 支持上下文延续，长时间复杂任务可分步完成
- **多语言支持** — 覆盖 Python、JavaScript/TypeScript、Go、Rust、Java 等主流编程语言


## 部署流程

1. 单击[部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-607beb0d64a348e9acf6)，进入服务实例部署界面，根据界面提示填写参数，可以看到对应询价明细，确认参数后点击**下一步：确认订单**。

    ![deploy.png](1.jpg)

2. 确认订单完成后同意服务协议并点击**立即创建**。

3. 等待部署完成后远程连接服务器。
    ![result.png](2.jpg)

4. 连接后执行以下命令启动 Claude Code：
    ```shell
    sudo su root
    cd /root
    claude
    ```
    ![result.png](3.jpg)

## 使用指南
请查看[官方文档](https://docs.anthropic.com/en/docs/claude-code)

### 使用须知

- 本工具为第三方开源项目，阿里云仅提供云资源和部署入口支持，不对工具自身功能、生成内容、执行结果、服务可用性及额外费用承担责任。