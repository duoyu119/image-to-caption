---
name: image-to-caption
description: This skill should be used when users provide photos and want to generate high-quality social media captions. It analyzes images and produces 6 short, aesthetic captions with a Japanese film subtitle style - focusing on concrete details and subtle emotions rather than abstract expressions.
license: MIT
allowed-tools:
disable: false
---

# Image to Caption

根据用户提供的照片，生成 6 条高质量的社交媒体文案。

## 核心风格定位

**日系电影字幕感**：像是枝裕和电影里的旁白，像《海街日记》里不经意的一句话，像坐在窗边随口说的观察。

## 使用场景

当用户提供一张或多张照片，并希望获得配套文案时，触发此 skill。

## 工作流程

### 1. 分析照片

识别照片类型并加载对应的风格指南：

| 照片类型 | 参考文件 | 状态 |
|----------|----------|------|
| 自然风光 | `references/style-guide-nature.md` | ✅ 可用 |
| 城市街景 | `references/style-guide-urban.md` | ✅ 可用 |
| 人物/家庭 | `references/style-guide-people.md` | ✅ 可用 |
| 静物/美食 | `references/style-guide-food.md` | ✅ 可用 |

### 2. 生成文案

基于风格指南，为每张照片生成 **6 条**文案。

### 3. 输出格式

```
📷 [照片描述/文件名]

1. [文案1]
2. [文案2]
3. [文案3]
4. [文案4]
5. [文案5]
6. [文案6]
```

## 通用写作原则

### ✅ 要做的

1. **写具体，不写抽象**
   - 写眼睛看到的东西，不写心里想的形容词
   - 好：「有户人家开着灯，黄的那一点」
   - 坏：「这种灰，是水墨画才有的颜色」

2. **用动作藏情绪**
   - 让景物自己"动"，情绪自然就在里面
   - 好：「太阳在湖面签了个到，然后下班了」
   - 坏：「湖面金灿灿的，像攒了一整天的好心情」

3. **像旁白，不像广告**
   - 像不经意说出口的话，不像精心设计的金句
   - 好：「窗户关着，不知道里面有没有人」
   - 坏：「这片蓝，值得专门跑一趟」

4. **留白，让读者自己补**
   - 说七分，留三分
   - 好：「湖面亮着，像忘了关的灯」

### ❌ 要避免的

| 类型 | 示例 | 问题 |
|------|------|------|
| 抽象抒情 | "带着咸味和远方" | 太文艺，像在写诗 |
| 广告腔 | "值得专门跑一趟" | 太像推荐语 |
| 直接点破情绪 | "觉得自己也变大了一点" | 应该让读者自己感受 |
| 过度比喻 | "水墨画的颜色" | 刻意感太强 |
| 网红句式 | "适合发呆的天气，适合发呆的地方" | 排比句容易显得油 |
| 情绪大词 | "孤独、遗憾、治愈、想念" | 不要直接说，要藏在画面里 |

### 🎬 语言节奏

- 短句为主，偶尔两句一组
- 不追求工整对仗
- 口语化，但不随便
- 像电影字幕，不要像广告语

## 场景风格指南

根据照片类型，读取 `references/` 目录下对应的风格指南文件，获取该场景特有的写作要点和参考样本。
