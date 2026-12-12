# 贡献指南

感谢关注 GrowDuAI 的项目！

本文档是**组织级默认贡献指南**，适用于组织内未单独提供贡献指南的仓库；
若仓库内有专属 `CONTRIBUTING.md`，以仓库内版本为准。

## 🗣️ 沟通约定

- 团队以中文沟通为主，Issue / PR 描述请使用中文
- 代码、标识符、commit 信息使用英文
- 讨论对事不对人，遵循[行为准则](/CODE_OF_CONDUCT.md)

## 🐛 提交 Issue

1. **先搜索**：确认没有已存在的重复 Issue
2. **用模板**：Bug 请附复现步骤、环境信息与日志（注意脱敏）
3. **聚焦**：一个 Issue 只讨论一个问题；发现新问题请新开 Issue

## 🔀 提交 Pull Request

1. **分支**：从 `main` 拉出特性分支，命名建议
   - `feat/xxx` 新功能、`fix/xxx` 缺陷修复、`docs/xxx` 文档、`refactor/xxx` 重构
2. **Commit 信息**：遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)
   - `feat:` 新功能　`fix:` 修复　`docs:` 文档
   - `refactor:` 重构　`test:` 测试　`chore:` 构建 / 杂项
3. **PR 描述**：说明做了什么、为什么、如何验证，并用 `Closes #123` 关联 Issue
4. **审查**：保持 CI 通过，经至少一位维护者 review 后合并
5. **合并**：默认使用 squash merge，保持主干历史整洁

## ✅ 代码要求

- **测试**：新功能与修复需附带测试，并保证现有测试全部通过
- **风格**：遵循仓库内的 lint / format 配置，不引入与本次变更无关的格式改动
- **文档**：影响使用方式的改动需同步更新文档（README、docs/ 等）
- **兼容性**：破坏性变更需在 PR 标题与描述中显著标注（如 `feat!:`）
- **安全**：不提交密钥、Token、内部地址等敏感信息

## 📄 许可

提交贡献即表示你同意按照目标仓库所附许可协议授权你的贡献。
