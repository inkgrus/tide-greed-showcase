# 浪来了别贪！TIDE GREED

一款 Godot 引擎开发的 2–4 人联机合作游戏：在退潮的海滩上挖宝、装袋、赶在涨潮前撤离。贪多装不下，贪久被浪卷——每一局都是在「再挖一铲」和「现在就跑」之间做选择。

A 2–4 player co-op game built with Godot: dig for treasure on a tidal flat, stuff your money bag, and evacuate before the tide returns. Greed is the core mechanic — every run is a choice between one more dig and getting out alive.

## 玩法 / Gameplay

- **挖宝**：在潮间带挖掘，宝物有重量和体积，钱袋装得越满跑得越慢
- **潮汐计时**：海水按波次上涨，撤离点有标记，错过时机就被浪带走
- **合作分工**：队友之间可以分工挖掘、搬运、望风，语音沟通（开发中）
- **局外成长**：用带回的金币升级工具和钱袋

## 技术 / Tech

- 引擎：Godot 4（GDScript）
- 联机：Steam P2P（开发中）
- 美术：手作低多边形风格，CC0 素材 + 程序化生成
- AI 辅助开发：使用开源大模型做素材生成与开发辅助，计划在 AMD MI300X（ROCm）上跑视频/素材生成管线

## 截图 / Screenshots

![角色与钱袋](screenshots/01_run_front_tiers.png)
![背负钱袋](screenshots/02_bag_straps_back.png)
![HUD 与教程条](screenshots/03_hud_tutorial_strip.png)
![撤离标记](screenshots/04_evac_marker.png)

## 状态 / Status

开发中（beta 阶段），核心玩法可玩，美术与联机持续打磨。源码为私有仓库，本仓库为项目展示页。

作者：独立开发者 / 计算机应用工程专业学生
