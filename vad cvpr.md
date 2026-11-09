### 1. 与对象级 VAD 的关系和对比

- 在相关工作和方法定位中明确 O-VAD 与 AnyAnomaly、*Track Any Anomalous Object* 的任务、输入、输出和是否依赖训练的区别。
- 将“从事件级推进到对象级”的表述改为更具体的“面向 LVLM 的对象级证据构建与归因”。

**实验：**

- 加入已有对象级或细粒度 VAD 的直接对比。

### 2. 候选框、YOLO 与最终责任框

- 画出完整流程：检测器产生候选框 → 候选筛选/轨迹关联 → LVLM 或选框器判断 → 输出责任框。
- 明确 YOLO 只负责候选生成还是参与责任判断，并报告候选框池是否对所有方法一致。
- 将候选覆盖、选框准确率和最终 O-Acc 分开报告，避免把检测器收益误归因于 CoVE。

**实验：**

- 统一候选框池对比：相同候选输入不同归因模块。
- 增加 oracle candidate、检测候选和最终选框三种上限/实际结果。
- 直接比较 Qwen 选框器、简单相似度选框和 LVLM 归因，分析选择器瓶颈
- 
### 3. ASP/TTP 子模块和插件能力
- **ASP/TTP 内部组件贡献不清。
** 相关性加权复合掩码、高斯平滑、透明度混合、方向箭头等子模块缺少独立消融。尚不清楚哪部分分别推动 AUC、E-Acc、O-Acc，也不清楚各部分组合是否必要。
<img width="887" height="435" alt="image" src="https://github.com/user-attachments/assets/45c3379e-4b4c-4443-a62c-ae1f283fc045" />

<img width="3200" height="1444" alt="image" src="https://github.com/user-attachments/assets/86f32d8a-144a-4170-a890-0c64ebb138cf" />

