# 柏宝绘 · 划线出图（POV 增强版）

在 [ST-BaiImage-CCExtra](https://github.com/J-orbit-S/ST-BaiImage-CCExtra) v0.2.6 基础上增加了两个按钮：**POV男 / POV女**。

划一段正文后，工具条除「⚡ 生成」「＋ 待生成」「✕」之外，多了两个蓝色按钮。点哪个，本次请求就会带上一段**强制视角**的任务备注。

## 安装

SillyTavern → 扩展 → 安装扩展 → 填：

```
https://github.com/justinstar123/ST-BaiImage-CCExtra-POV
```

⚠️ 如果原来装过 `ST-BaiImage-CCExtra`，装完这个请到扩展目录里**停用或删除旧的**，否则会出现两套划线按钮。

## 改了什么

| 文件 | 改动 |
|---|---|
| `src/ui/trigger.ts` | 浮出条加 `POV男`、`POV女` 两个按钮；忙态与「生成」一起隐藏；工具条加换行与 94vw 宽度上限 |
| `src/runner/runSelection.ts` | 新增 `POV_NOTES`，把强制视角约束作为 `taskNote` 拼进本次请求 |
| `src/runner/result.ts` | `RunOptions` 增加 `pov?: 'male' \| 'female'` |
| `src/ui/trigger.test.ts` | 按文字找按钮，不再依赖下标 |

其余代码与上游逐字一致（vendored 部分未改）。602 个测试全过。

## POV 按钮注入的约束

```
【本张强制视角｜male pov】这不是建议，是硬约束：不得改判第三人称
- Base 必须含 pov 与 male pov；不写 from above
- 镜头是男主的眼睛，他的可见部位只写进 Base，绝不进 characters[]
- characters[] 只放画框内被观察的人
- head out of frame 只写 Base
- 不写 standing / hips in frame 这类把持机者当被拍对象的词
- 信息不足就出单人局部，也不退回双人第三人称
```

## 说明

- 两个按钮只影响**本次请求的任务备注**，不修改柏宝绘的任何设置；不点就与上游行为一致。
- 版本号：本仓库 `0.2.7`；上游锚点 `0.2.6`。
- 仅发布构建产物（`dist/index.js`），源码改动见上表。
