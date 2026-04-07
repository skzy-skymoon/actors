# 模板说明

本目录提供**空模板**，用于快速创建新的场景包和角色包。

## 使用方法

### 创建新场景

```bash
cp -r templates/scene-template/ actors/scenes/your_scene_id/
# 编辑 scenario.json、SCENARIO.md、WORKFLOW.md、characters.json
```

### 创建新角色

```bash
cp -r templates/character-template/ actors/characters/your_role_id/
# 编辑 ROLE.md
# 将 scenes/_your_scene_id_/ 重命名为实际的 sceneId
# 将 skills/_your_skill_id_/ 重命名为实际的 skillId（可选）
```

## 文件说明

### 场景模板 `scene-template/`

| 文件 | 说明 |
|------|------|
| `scenario.json` | 场景元数据（含阶段定义），替换 `your_scene_id` 等占位符 |
| `SCENARIO.md` | 场景描述 |
| `WORKFLOW.md` | 编排说明（阶段、交付物传递、转换条件） |
| `characters.json` | 兜底角色池 |
| `resources/` | 场景共享资源目录 |

### 角色模板 `character-template/`

| 文件 | 说明 |
|------|------|
| `ROLE.md` | 角色人格核心（L1），替换 `your_role_id` 等占位符 |
| `scenes/_your_scene_id_/SCENARIO.md` | 角色在某场景中的行为（L2），重命名为实际 sceneId |
| `skills/_your_skill_id_/SKILL.md` | 可选：技能规程（L3），重命名或删除 |
| `resources/` | 角色跨场景共享资源 |
