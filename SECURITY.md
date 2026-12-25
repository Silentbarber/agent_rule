# 公开发布安全边界

不要上传 API key、OAuth token、Cookie、密码、capability、session 材料、auth 文件、私有配置、MCP 环境变量、带凭据的 URL、完整会话、SQLite 对话库、工具日志、附件、个人信息、绝对路径、内网地址、私有数据或未公开研究材料。

可以上传抽象后的工作原则、角色定义、无个人信息的提示词、通用检查清单和公开来源。

发布前检查 git diff、文件清单和敏感词。搜索 auth、token、secret、password、api_key、Bearer、绝对路径和内部域名。检查示例是否包含真实项目名、用户目录、邮箱、IP、研究数据或完整提示词。确认 gitignore 覆盖会话、数据库、配置和认证文件。发现真实密钥时停止复制并建议撤销或轮换。
