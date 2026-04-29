---
name: 汽水音乐发布
description: AI音乐上传到汽水音乐的自动化技能。当用户说"上传歌曲到汽水音乐"、"发布音乐"、"汽水音乐"等时触发。此技能自动化完成：打开汽水音乐→发布全曲→添加10首歌曲→填入标题和歌词→设置专辑信息→保存。
tags: [自动化, 音乐, 抖音, 汽水音乐]
执行环境: CDP浏览器 + MiniMax API
---

# 汽水音乐发布技能

## ⚠️ 关键警告（违反将导致任务失败）

### 错误1：顺序绝对不能颠倒
- **必须先**：点击"点击添加歌曲"9次创建10首歌曲槽位
- **然后才能**：填标题和歌词
- 违反此顺序将导致页面结构错乱，无法正确填写

### 错误2：换行符必须正确
- **正确**：`\n`（JavaScript模板字符串中的真实换行）
- **错误**：`\\n`（会被当成字面量"\n"而不是换行）
- 在CDP脚本中使用模板字符串时直接写`\n`

### 错误3：必须验证每一步
- 每步操作后必须截图验证
- 验证成功后再进行下一步
- 操作无效时停止排查，不要盲目继续

## 自动化流程

### 第一步：打开浏览器并导航
```
目标: https://music.douyin.com/console
操作: 使用CDP连接现有Chrome浏览器，端口3456
```
验证：截图确认页面加载完成

### 第二步：进入音频投稿页面
```
1. 点击顶部导航的"我的音乐"（aria-label="进入我的音乐页面"）
2. 点击顶部导航的"音频投稿"（aria-label="进入音频投稿页面"）
3. 在全曲作品卡片上点击"发布全曲"
```
验证：截图确认进入发布页面

### 第三步：添加歌曲（必须先执行！）
```
1. 默认已有1首歌
2. 点击"点击添加歌曲"按钮9次，变成10首
3. 每天限额10首
```
验证：截图确认歌曲槽位已创建

### 第四步：填入歌曲标题和歌词
```
对于每首歌（1-10），标题使用对应索引的input，歌词使用对应索引的textarea：

歌曲序号 | 标题input索引 | 歌词textarea索引
---------|--------------|-----------------
歌曲1    | input[0]     | textarea[0]
歌曲2    | input[4]     | textarea[1]
歌曲3    | input[8]     | textarea[2]
歌曲4    | input[12]    | textarea[3]
歌曲5    | input[16]    | textarea[4]
歌曲6    | input[20]    | textarea[5]
歌曲7    | input[24]    | textarea[6]
歌曲8    | input[28]    | textarea[7]
歌曲9    | input[32]    | textarea[8]
歌曲10   | input[36]    | textarea[9]

标题input的placeholder是"请输入"

填入方法（React兼容）：
var setter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, "value").set;
setter.call(input, "歌曲标题");
input.dispatchEvent(new Event("input", { bubbles: true }));
input.dispatchEvent(new Event("change", { bubbles: true }));

歌词换行：直接使用\n，不要转义
setter.call(textarea, "第一行\n第二行\n第三行");
```
验证：每首歌填完后截图确认

### 第五步：生成专辑封面
```
要求: 1440x1440 像素
工具: MiniMax image-01 API
端点: POST https://api.minimaxi.com/v1/image_generation
认证: Bearer YOUR_MINIMAX_API_KEY
生成后用sips调整: sips -z 1440 1440 input.jpg --out output.jpg
```

### 第六步：设置专辑信息
```
- 专辑名称：每次要换新名字（不能和旧专辑同名）
- 专辑介绍：填写专辑主题和歌曲简介
- 专辑封面：上传到页面
```
验证：截图确认专辑信息已填

### 第七步：保存
```
滚动到页面底部，点击"保存"按钮
```

## 手动操作（用户完成）

- 上传每首歌的音频文件（mp3）
- 上传专辑封面图
- 发布
- 签署授权协议

## 注意事项

1. **URL必须是 https://music.douyin.com/console**（不是creator！）
2. 每天只能上传10首歌
3. 封面图必须是1440x1440像素
4. 歌词字符数建议在300-600之间
5. 专辑名称每次要换新，不能用旧名字
6. **不要填括号内的标注**（如[Verse]、[Chorus]等），只填纯歌词
7. 歌词使用真实换行符`\n`
