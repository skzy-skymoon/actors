# 在 resources/ 目录下放置场景共享资源

## 建议的目录结构

```
resources/
├── templates/          # 模板文件（文档模板、代码模板等）
├── guidelines/         # 规范与准则
└── checklist.md        # 检查单（可选）
```

## 说明

此目录用于存放**场景级共享资源**——所有参与角色都可以引用的素材。

如果一个资源只属于某个角色，应放在角色包的 `resources/` 中。
如果一个资源只属于某角色在某场景中的专用素材，应放在 `characters/{roleId}/scenes/{sceneId}/resources/` 中。
