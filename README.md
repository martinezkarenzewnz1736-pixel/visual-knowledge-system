# 视觉知识复利系统 · Visual Knowledge Compound System

> 一套给 Claude Code 用户的视觉积累工具
> 每拆解一张好图，知识库就厚一点，下次生图就准一点

---

## 这是什么

婚礼摄影 / Fine Art 摄影方向的 **Claude Code 知识系统**，包含：

- `/拆解` skill —— 像伦敦艺术学院教授一样分析任意图片，提炼视觉原则存入知识库
- `/生图` skill —— 读取积累的知识库，生成伦敦艺术学院级别的 AI 提示词
- `visual-principles.md` —— 视觉知识库主文件（构图/光影/调色/情绪/器材规律）
- `knowledge/cases/` —— 7个风格案例拆解（黑白纪实/意式经典/希腊旅拍/南洋/中式/横版/自然）

---

## 快速开始

### 1. 安装 skill 文件

```bash
mkdir -p ~/.claude/commands
cp 生图.md ~/.claude/commands/
cp 拆解.md ~/.claude/commands/
```

### 2. 安装知识库

```bash
mkdir -p ~/.claude/knowledge
cp -r knowledge/* ~/.claude/knowledge/
```

### 3. 在 Claude Code 里使用

**拆解一张图：**
打开 Claude Code，输入 `/拆解`，然后把图片拖进来，或粘贴图片链接。

**生成 AI 提示词：**
输入 `/生图 我想拍托斯卡纳风格的婚礼照片`

---

## 复利逻辑

```
你拍/看到一张好图
      ↓
/拆解 → 提炼原则 → 追加到 visual-principles.md
                          ↓
                  下次 /生图 读取
                          ↓
              生成更精准的 AI 提示词
                          ↓
                  生成更好的图
                          ↓
                  继续 /拆解 ...
```

每一次循环，知识库变厚，提示词变准。这就是复利。

---

## 知识库现状（2026-06-02）

| 类型 | 数量 |
|------|------|
| 构图原则 | 6 条 |
| 光影规律 | 6 条 |
| 调色方案 | 7 套（Portra/HP5/意式琥珀/法式灰调/热带清透/地中海蓝白/水墨留白）|
| 情绪触发词 | 10 个 |
| 服装×场地×器材组合 | 10 种 |
| 参考艺术家 | 34 位 |
| 案例拆解 | 7 个风格系列 |

---

## 案例来源

知识库内容来自：
- **20位全球顶级婚礼摄影师**分析（完整摄影师索引见 [wedding-masters](https://github.com/martinezkarenzewnz1736-pixel/wedding-masters)）
- **75张 AI 生图**风格拆解（黑白/意式经典/横版/南洋/希腊旅拍/中式/自然）

---

## 配套项目

**婚礼摄影师索引 + AI 生图图集：**
https://github.com/martinezkarenzewnz1736-pixel/wedding-masters

在线预览：
https://martinezkarenzewnz1736-pixel.github.io/wedding-masters/全球顶级婚礼摄影师索引.html

---

## 扩展方向

- 把自己拍的照片跑 `/拆解`，建立个人风格原则
- 积累到 50+ 条原则后，`/生图` 的精准度会有质的提升
- 可以按主题建立子知识库（人像/风光/纪实/商业）

---

## 许可

MIT License — 随便用，随便改，标个出处就好。
