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

两个按钮是**镜像**关系：同一段正文，只换「谁在拍、拍谁」，动作一个都不改。

| | POV男 | POV女 |
|---|---|---|
| 观察者（镜头） | 男主 | 女主 |
| characters[] | 只有女主 | 只有男主 |
| 他在下 / 她在下 | 他在上方 → `from above` | 她在下方 → `from below` |
| 默认景别 | `upper body`（带她的上半身） | `upper body`（带她的胸口与锁骨） |
| 禁止 | `high-angle pov` | 把 `high-angle pov` 当默认 |

完整规则（v0.2.8）：

```
【本张强制视角｜male pov｜硬约束，不得改判第三人称】
1. 观察者＝男主；被观察者＝女主。对调成 female pov 才是另一个按钮
2. 动作保持正文原样，只换机位与入画的人
3. 机位方向看相对高度：他在上方 → from above；她在上方 → from below；同高不写。绝不写 high-angle pov
4. Base 必须含 pov, male pov, 1girl, 机位方向词, 景别, 场景, 环境光, 他在画框边缘的可见部位
5. characters[] 只放女主，必须写外貌/服装/姿态/一个主表情/一个视线；男主绝不建块
6. 他的头默认不在画内；她的头被裁时 head out of frame 写进她自己那块
7. 景别按接触点取；选了 close-up 就不许写 standing / full body
8. 禁止第三人称双人构图、把男主当被拍对象、方向词自相矛盾
9. 信息不足只出单人局部，不退回双人第三人称
```

## 说明

- 两个按钮只影响**本次请求的任务备注**，不修改柏宝绘的任何设置；不点就与上游行为一致。
- 版本号：本仓库 `0.2.9`；上游锚点 `0.2.6`。
- 仅发布构建产物（`dist/index.js`），源码改动见上表。
