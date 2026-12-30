# 角色多视角一致性专项研究

## 1. 研究目标

解决同一角色在不同视角、表情和场景下生成图片时，面部结构与人物身份发生变化的问题。

## 2. 研究顺序

采用串行研究，不同时开展多个项目。

| 项目 | 状态 |
|---|---|
| [GeoFace](https://github.com/cvlab-kaist/GeoFace) | 当前研究对象 |
| [FaceLift](https://github.com/weijielyu/FaceLift) | 第二阶段 |
| [HQ-Head](https://github.com/Biggaoga/HQ-Head-Generation) | 待研究 |
| [SpinMeRound](https://github.com/spin-me-round/SpinMeRound) | 待研究 |
| [DiffPortrait360](https://github.com/FreedomGu/Diffportrait360) | 待研究 |

## 3. GeoFace 条件审核

| 审核项目 | 当前状态 |
|---|---|
| 源码公开与 Fork | 已完成 |
| 模型权重来源 | 已确认，待下载校验 |
| 运行环境与依赖 | 已识别，待实际安装 |
| Apple Silicon 兼容性 | 原版不支持 CUDA 之外的直接推理 |
| 相机参数与输入规范 | 已识别，待验证 |
| FLAME 资产与许可证 | 待确认获取及使用条件 |
| 虚构角色适用性 | 待实测 |
| 三维面部重建 | 待实测 |
| 后续生图集成 | 待实测 |

当前结论：有条件进入实验准备阶段，尚未完成运行与效果验收。

## 4. 实施及验收顺序

1. 完成依赖及许可证审核。
2. 建立独立运行环境。
3. 下载并验证模型权重。
4. 运行官方测试样例。
5. 使用统一角色参考图进行多视角生成。
6. 验证人物身份、五官比例及视角准确性。
7. 验证三维面部网格。
8. 验证后续生图的一致性。
9. 保存实际输出、运行日志及验收结果。

禁止仅通过理论分析判定测试通过。

GeoFace 专项研究完成并记录结果后，再启动 FaceLift 研究。

所有实验均在独立分支进行，不修改上游源码或现有项目。
