# qishui-music-skill

<div align="center">

![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

**让 AI 音乐发布变得前所未有的简单**

一键自动发布 AI 音乐到汽水音乐，告别手动重复操作

[安装教程](#安装) · [使用方法](#使用) · [功能特性](#功能) · [效果展示](#效果)

</div>

---

## 痛点

每次发布 AI 音乐到汽水音乐，都要：
- 手动一首一首添加歌曲
- 重复填写歌曲标题和歌词
- 手动上传专辑封面
- 手动设置专辑名称和介绍

**10 首歌 = 30 分钟繁琐操作**

现在，告诉 Claude 一句「发布音乐到汽水音乐」，剩下的全部自动完成。

---

## 功能

### 🎵 全流程自动化

| 步骤 | 说明 |
|------|------|
| 1 | 自动打开汽水音乐创作者后台 |
| 2 | 自动添加 10 首歌曲槽位 |
| 3 | 自动填入歌曲标题和歌词（支持真实换行） |
| 4 | 自动生成 1440×1440 专辑封面（MiniMax API） |
| 5 | 自动设置专辑名称和介绍 |
| 6 | 自动保存 |

### 🎨 智能封面生成

- 调用 MiniMax image-01 API 生成专辑封面
- 自动裁剪为 1440×1440 像素标准尺寸
- 无需手动 PS

### ⚡ 高效稳定

- 每天限额 10 首，自动处理
- 每步操作后截图验证，确保无误
- React 动态页面完美兼容

---

## 安装

### 前置要求

- [Claude Code](https://claude.com/code) 已安装
- macOS 或 Linux 系统
- Chrome 浏览器（已打开开发者模式，CDP 端口 3456）
- MiniMax API Key（如需生成封面）

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/sundaygod1207/qishui-music-skill.git
cd qishui-music-skill

# 2. 移动技能到 Claude Code 技能目录
mkdir -p ~/.claude/skills/qishui-music
cp SKILL.md ~/.claude/skills/qishui-music/

# 3. 重启 Claude Code 或重新加载技能
```

安装完成！

---

## 使用

### 触发方式

在 Claude Code 中输入以下任一指令：

```
上传歌曲到汽水音乐
发布音乐到汽水
汽水音乐发布
```

### 操作流程

1. **Claude 自动打开浏览器** → 进入汽水音乐创作者后台

2. **你只需上传音频文件**（mp3 格式，10 首）

3. **Claude 自动完成**：
   - 填入标题和歌词
   - 生成专辑封面
   - 设置专辑信息
   - 保存

4. **你完成手动步骤**：
   - 上传专辑封面
   - 点击发布
   - 签署授权协议

### 效果截图

> 自动化填写标题和歌词
> 自动化生成专辑封面

---

## 配置

### MiniMax API Key

如果需要生成专辑封面，需要配置 MiniMax API Key：

1. 获取 API Key（Bearer Token）
2. 打开 `SKILL.md` 文件
3. 找到 `认证: Bearer sk-xxx` 这一行
4. 替换为你的 API Key

> 没有 MiniMax API Key 也能使用基础功能（手动上传封面即可）

### CDP 端口

默认使用端口 `3456`。如需修改，编辑 `SKILL.md` 中的端口配置。

---

## 技术原理

| 技术 | 说明 |
|------|------|
| CDP (Chrome DevTools Protocol) | 控制浏览器自动操作 |
| MiniMax image-01 API | AI 生成专辑封面 |
| React 事件注入 | 兼容动态页面 |

---

## 常见问题

**Q: 提示「无法连接浏览器」怎么办？**

A: 确保 Chrome 已打开开发者模式，且 CDP 端口未被占用。重启 Chrome：
```bash
# macOS
open -a "Google Chrome" --args --remote-debugging-port=3456

# Linux
google-chrome --remote-debugging-port=3456
```

**Q: 歌词中的 [Verse]、[Chorus] 标注会被发布吗？**

A: 不会。技能会自动过滤括号内的标注，只发布纯歌词。

**Q: 每天只能发 10 首吗？**

A: 这是汽水音乐平台的限制，不是技能限制。

---

## 贡献

欢迎提交 Issue 和 Pull Request！

---

## 更新日志

### v1.0.0 (2026-04-24)
- 初始版本发布
- 支持全流程自动化
- 支持 MiniMax 封面生成

---

## 最后

如果这个技能帮你省了时间，**Star ⭐ 就是最大的支持**。

有问题？ [提交 Issue](https://github.com/sundaygod1207/qishui-music-skill/issues)

---

<div align="center">

Made with ❤️ by [SundayGod](https://github.com/sundaygod1207)

</div>
