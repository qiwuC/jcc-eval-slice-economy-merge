# 技术选择与修复决策记录

按时间顺序记录关键决策，每条含「决策—理由」。

## D1. 开发验证在现有工作工程进行，仓库只归档工程子集
- 决策：代码开发与 Play Mode 验证在 `F:\Unity Projects\2D自走棋`（Unity 6000.6.4f1 工作工程）完成；仓库 `project/` 只归档可运行子集：`Assets/Scripts`、`Assets/Scenes`、`Assets/Settings`（URP 2D 管线资产，场景依赖）、`Assets/TextMesh Pro`（TMP Essentials，运行必需）、`Packages/manifest.json`、`Packages/packages-lock.json`、`ProjectSettings/` 全部。
- 理由：复用已连接 Codely Bridge 的运行中编辑器做 Play Mode 断言；排除 `Library/`、`Temp/`、`Logs/`、`UserSettings/`、`.codely-cli/` 等本地数据，保持仓库 8MB 内。

## D2. UI 使用 TextMeshPro，Essentials 由 eval 直接导入
- 决策：UI 文本用 TMP（符合本机全局偏好）。工程初建无 TMP Essentials，通过 Bridge eval 调 `AssetDatabase.ImportPackage` 导入 ugui 包内 `Package Resources/TMP Essential Resources.unitypackage`（Unity 6 的 TMP 内嵌于 `com.unity.ugui` 2.6.0，无独立 `com.unity.textmeshpro` 包，故未按 TMPChineseFont 技能默认路径查找）。
- 理由：用户指令要求全程不得停下询问，技术决策自行做出并记录。导入一次成功，验证 `TMP Settings.asset` 存在。
- 附带决策：UI 文案用英文/数字（`Gold: 77` 等），避免 TMP 默认 LiberationSans 缺中文字形；中文提示语（「金币不足」）保存在内部字段用于断言，UI 显示对应英文。

## D3. 棋子为纯数据对象
- 决策：`ChessPiece`/`PieceConfig` 是 `[Serializable]` 数据类，`bench` 为 `List<ChessPiece>`，不实例化 GameObject。
- 理由：切片无战斗与棋盘，省去 GameObject 生命周期管理；Inspector 直接可见；合成只是列表操作，状态断言简单可靠。

## D4. 2 星属性用 double 计算 floor(x×1.8)
- 决策：`(int)Math.Floor(config.baseHp * 1.8)`（double）而非 `Mathf.FloorToInt(x * 1.8f)`。
- 理由：float 的 1.8 有正负 epsilon，`200*1.8f = 359.9999…` 会错误下取整到 359；double 下 `200*1.8 = 360.00000000000004` 正确得到 360，`101*1.8 = 181.800…4` 得 181。全部整型输入安全。

## D5. 利息按结算前金币计算
- 决策：`EndRound()` 先记 `goldBefore` 算利息，再按「基础收入→利息→连胜/连败奖励」顺序入账。
- 理由：验收 B1 要求 gold=49 利息 4、gold=50 利息 5，即利息基数是本回合结算开始时的存款（与金铲铲规则一致）。

## D6. 单场景运行时装配 + 协程验收驱动
- 决策：场景只含一个挂 `GameBootstrap` 的空对象，Awake 时创建 `GameRoot`（挂 EconomyManager/ShopManager/BenchManager）与 UI Canvas（TMP 文本 + 2 按钮）；`PhaseRunner` 在 Play 开始后按协程顺序执行阶段 1→2→3 全部断言，逐条追加写 `results/playmode_log.txt`，静态字段 `finished/passedCount/failedCount` 供外部（Bridge eval）轮询。
- 理由：无需手工搭场景、可重复执行；一次 Play 出全量证据；eval 在 Play/Editor 域切换场景下读静态字段稳定。

## D7. 商店刷新随机填充、验证用 ForceSetSlot 固定输入
- 决策：`FillSlots()` 每槽 50/50 随机两种棋子，不扣卡池（切片边界）；验证器通过 `ForceSetSlot(i, id)` 固定槽位内容再调用 `TryBuyShopSlot`。
- 理由：购买/合成逻辑断言需要确定性输入，随机性仅保留在真实刷新路径中。

## D8. 修复记录（验收运行前）
- `GameBootstrap.cs` 中 `Button.onClick.AddListener(shop.TryRefreshShop)` 编译失败 CS0407（`UnityEvent` 需要 void 委托），改为 `() => shop.TryRefreshShop()`。发生在任何验收运行之前。
- PhaseRunner B3 账本初版存在「连胜奖励 +1 记账错误」与「校准步使断言同义反复」两处模型错误，在首次运行前重写为严格期望模型（streak=1 奖励 0；每步 gold/ones/twos/bench 全量核对）。此为开发期迭代，未产生 FAIL 断言记录。

## D9. Play Mode 触发与编辑器控制
- 决策：编译用 `tuanjie command editor refresh/compile`（等待导入与编译完成并返回诊断），进 Play 用 `tuanjie command editor play`（等待域重载稳定），结果用 eval 读 `PhaseRunner` 静态字段。
- 理由：后台编辑器不处理文件监视事件，必须显式 refresh；eval 在域切换瞬间会把 Play 退出到 Editor 域，故先 play 等稳定再轮询。

## D10. 仓库身份与远端
- 决策：仓库局部身份 `qiwuC <qiwuC@users.noreply.github.com>`（与全局一致，仍做局部配置）；远端 `https://github.com/qiwuC/jcc-eval-slice-economy-merge.git`，分支 main。
- 理由：评测任务指定。

## D11. 新模型复跑的方法与公平性约束（2026-12-02）
- 决策：切换大模型（混元4）后，复跑顺序固定为「环境检查 → 设置核验 → Play Mode 全量验收 → 归档推送」；复跑**不修改任何游戏代码**，仅新增证据与对比文档；用 SHA256 比对 7 个 `.cs` 与场景文件确保与基线等价。
- 理由：评测对比要求条件一致；若复跑中擅自改代码，会把「模型差异」与「代码差异」混淆，对比表失去意义。
- 决策：基线模型型号未在会话中显式提供，对比表记为「切换前模型」并注明不臆测；本轮按用户声明记为「混元4」。
- 理由：阶段4规则要求内容真实反映实测结果、不得编造。
- 决策：编辑器重启带来的 PID/Bridge 端口变化记录在环境检查中并判定为进程级非影响因素；不重启、不重装 Bridge。
- 理由：Bridge `State ready`、编译 0 错误、场景与脚本哈希一致，环境足以支撑复跑。
- 决策：对比结论限定为「验收结果与产物状态的一致性」，不把「开发耗时/修复次数」当作模型能力优劣的量化依据。
- 理由：基线轮含从零开发与 2 处开发期修复，复跑轮只做验证与归档，两轮工作量口径不同。

## D12. 第三轮横向复跑（Deepseek-V4.1-flash，max）与跨 Play 静态累计处理
- 决策：按与混元4 轮相同的「环境检查 → 设置核验 → Play Mode 验收 → 归档推送」流程执行第三轮复跑；不修改任何游戏代码；三方断言逐行比对（基线 vs DeepSeek、混元4 vs DeepSeek）。
- 理由：横向对比要求条件等价；用户补充了基线模型信息（GLM5.3-flash-MAX，max 思考强度）与混元4 思考强度（high），对比表据此修正，不再写「型号未提供」。
- 决策：发现本项目 Play Mode **不重载域**（静态字段跨 Play 会话保留），导致本轮首次 Play 的 `passedCount` 汇总为 146（73+73），但该段 73 条断言本身完整。处理：eval 反射重置 `finished/passedCount/failedCount` 后干净重跑，得到 73/0；归档干净段，过程段保留在全量日志中并在此记录。
- 理由：汇总计数是状态字段而非验收结论；断言逐条完整才是判定依据。重置静态后重跑保证本轮计数干净、可与其他两轮直接对比，同时不隐瞒现象。
- 决策：环境核验中确认本轮编辑器未重启（PID 41968/端口 8906 与混元4 轮相同），如实记录与基线轮的差异。
- 理由：真实反映实测状态，避免臆测环境一致性。
