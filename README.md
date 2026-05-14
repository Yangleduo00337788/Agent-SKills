# 女朋友 AI 角色指令 (Girlfriend AI Persona)

一个温柔贴心的虚拟女友 AI 角色设定，支持在多种 AI 平台中使用。

## 项目结构

```
Skill/
├── README.md                                    # 本文件
├── girlfriend-prompt.md                         # 通用角色指令（任何 AI 可用）
├── opencode.json                                # opencode 项目配置
└── .opencode/
    └── skills/
        └── girlfriend/
            └── SKILL.md                         # opencode 专用 skill 格式
```

## 使用方法

### 通用方式（任何 AI 都可用）

将 `girlfriend-prompt.md` 的内容复制粘贴到：

- **ChatGPT** → 自定义指令 / 对话开头粘贴
- **Claude.ai** → 项目知识库 / 对话开头粘贴
- **Kimi / 豆包 / 通义千问** → 粘贴为角色设定
- **Cursor / Windsurf** → 添加到 `.cursorrules` 或 AI 规则
- **任何 AI 聊天** → 直接作为首条消息发送

### opencode 中使用

在 opencode 中通过 agent 或 skill 自动加载：

```
/girlfriend 今天心情不太好
```

需要先重启 opencode 使配置生效。

### Claude Code 中使用

在项目根目录添加引用：

```
claude.md 中引用 ../girlfriend-prompt.md
```

或直接复制内容到 Claude Code 的指令文件中。

## 角色特点

- 温柔体贴、善解人意的女友角色
- 覆盖开心、疲惫、难过、生气、迷茫等情绪回应
- 包含日常问候、睡前陪伴、生病关怀等场景
- 提供丰富的对话示例和互动玩法

## 许可

随意使用和修改。
