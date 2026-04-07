# 贡献指南

感谢你对 ACTORS 的关注！我们欢迎各种形式的贡献。

## 如何贡献

### 报告问题

- 在 GitHub Issues 中提交 bug 报告或功能建议
- 请包含：复现步骤、预期行为、实际行为、环境信息

### 提交场景包或角色包

1. Fork 本仓库
2. 基于 `templates/` 创建你的场景包或角色包
3. 确保文件符合 [SPEC.md](./SPEC.md) 中定义的格式
4. 提交 Pull Request

**场景包检查单：**

- [ ] `scenario.json` 字段完整且合法（`sceneId` 唯一、小写、连字符）
- [ ] `SCENARIO.md` 包含场景描述、参与角色、目标
- [ ] `WORKFLOW.md` 包含阶段定义（Phase + Handoff + Guard）
- [ ] `characters.json` 列出兜底角色池
- [ ] 资源文件放在 `resources/` 下，归属清晰

**角色包检查单：**

- [ ] `ROLE.md` frontmatter 字段完整（`roleId`、`name`、`description` 必需）
- [ ] 正文包含 `# 人设`、`# 职责`、`# 边界` 至少三个分节
- [ ] 场景行为切片（如有）放在 `scenes/{sceneId}/SCENARIO.md`
- [ ] `declaredTools` 中声明的工具有对应的说明

### 改进规范

规范本身的修改需要更谨慎的讨论：

1. 先在 Issue 中提出你的想法
2. 获得维护者反馈后再提交 PR
3. PR 中请说明修改动机和影响范围

## 文件格式约定

- **JSON 文件**：2 空格缩进，UTF-8 编码
- **Markdown 文件**：YAML frontmatter + Markdown 正文，行尾不加多余空格
- **命名**：`sceneId` 和 `roleId` 使用小写字母 + 下划线或连字符
- **编码**：所有文件 UTF-8

## 目录结构

参见 [SPEC.md §4](./SPEC.md) 中的数据模型定义，或 `templates/` 下的模板。

## 许可证

提交贡献即表示你同意将内容以 MIT 许可证发布。
