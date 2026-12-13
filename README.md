**简体中文** · [English](README.en.md)

# Barry

![Barry：站立三个角度，以及走路、坐下、握手三段动画](preview.png)

Barry 是一只在 2026 年离开的狗狗。主人想再看到它走路的样子，于是四位学生一起做了 PetFlow——一条流水线，能把一只狗的照片变成会走路、坐下、握手、随叫随到的 3D 狗。这里是 Barry 的模型，也是这条流水线带回家的第一只狗。把它分享出来，送给每一位失去过狗狗、想有一个起点的人。

## 仓库内容

| 文件 | 内容 |
|---|---|
| `barry.glb` | Barry 的模型：1 个网格（约 4 万个三角面）、2 张贴图、42 根骨骼、21 段动画。7.8 MB，glTF 2.0 格式 |
| `preview.png` | 用 Blender 渲染的模型本身：站立三个角度，以及走路、坐下、握手 |
| `LICENSE` | 知识共享 署名 4.0 国际许可协议（CC BY 4.0）的英文原文 |

21 段动画：待机、看向主人、好奇、向左看、向右看、摇尾巴、走路、小跑、奔跑、坐下、坐着、起立、握手（左爪、右爪）、趴下、睡觉、起身、眨眼、张嘴、吐舌头、喘气。

## 如何使用

`barry.glb` 是标准的 glTF 2.0 文件，任何能读取 glTF 的软件都能打开：Blender、游戏引擎、网页查看器。

- **Blender**：文件（File）→ 导入（Import）→ glTF 2.0。每段动画导入后各占一条 NLA 轨道。
- **Godot、Unity、three.js**：像导入其他 glTF 文件一样导入即可，得到的是一个绑定好骨骼、带动画的模型。
- **只想看一看**：把文件拖进任意在线 glTF 查看器。

## 制作过程

Barry 的照片 → 图像模型画出的四视图 → [Tripo](https://www.tripo3d.ai) 生成的 3D 模型 → 迁移一只参考狗的动作，并用脚本在 Blender 中修正 → 发布前按固定标准逐项检测。完整方法写在我们的课程期末报告里（香港大学 COMP7607）：*PetFlow — Bring Your Dog Home Again*。PetFlow 的代码本身没有公开。

## 更多关于 Barry

如果你想更了解 Barry，欢迎关注它的 Instagram：[@barryinthewonderland](https://www.instagram.com/barryinthewonderland)。

## 许可协议

模型和动画以[知识共享 署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)发布：可以使用、修改、分享，包括商业用途，只需署名“Barry — PetFlow 团队，香港大学”。

Barry 的照片不在本次发布的范围内。

献给 Barry——也献给每一只在彩虹桥另一端等候的狗狗。
