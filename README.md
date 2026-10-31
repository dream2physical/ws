# ws

具身智能工作区。项目代码按「项目源 / vendor 派系」以数字前缀组织，每个子项目作为
git submodule 管理（详见 [AGENTS.md](AGENTS.md) 的新增 submodule 检查清单）。

## series 目录表

| 前缀 | 目录 | 项目 | 说明 |
|---|---|---|---|
| 100- | [100-openVLA](100-openVLA/) | OpenVLA | Prismatic-VLM 7B 单步动作预测；含 LIBERO 仿真评测链路（submodule：repos/openvla、repos/LIBERO） |
| 101- | [101-pi-serial-models](101-pi-serial-models/) | π 系列（π₀/π₀.₅/ACT） | lerobot v0.6.2 微调与 LIBERO/ALOHA 评测全链路（submodule：repos/lerobot-main） |
| 104- | [104-unitreerobotics](104-unitreerobotics/) | Unitree 机器人 | UnifoLM-WMA 世界模型交互 + G1/Z1 mjlab RL 训练评测（submodule：repos/unifolm-world-model-action；repos/unitree_rl_mjlab 待补 gitlink） |
| 200- | [200-video](200-video/) | 音视频生成 | ComfyUI + MiniMax H3 本地部署（主体应用型：根级 submodule ComfyUI，权重软链见 miniMax/README.md §4） |
