# 复跑前置环境与设置检查记录（新模型：混元4）

检查时间：2026-12-02 15:39~15:41 (+08:00)
检查目的：切换大模型后，先确认执行环境与设置与基线一致，再复跑验收，保证对比条件公平。
检查方式：只读命令 + Bridge eval，未修改任何游戏代码或工程设置。

## 1. 环境检查

| 检查项 | 命令 / 方法 | 实测结果 | 与基线（2026-11-24）对比 |
| --- | --- | --- | --- |
| git 版本 | `git --version` | 2.55.0.windows.5 | 一致 |
| 仓库状态 | `git status --short` | 无输出（工作区干净） | 一致 |
| 分支 / HEAD | `git rev-parse --abbrev-ref HEAD` / `git log --oneline -1` | main / `cf0a844 Add JCC economy loop and 3-star merge eval slice with Play Mode acceptance suite` | 与基线提交一致 |
| 身份设置 | `git config user.name/user.email` | 局部与全局均 `qiwuC <qiwuC@users.noreply.github.com>`；`core.quotepath=false` | 一致 |
| 远程设置 | `git remote -v` | `https://github.com/qiwuC/jcc-eval-slice-economy-merge.git`（fetch/push） | 一致 |
| 仓库文件 | 递归统计（排除 .git） | 148 文件，7.79 MB | 一致 |
| Unity 编辑器进程 | `Get-Process Unity` | PID 41968，标题 `2D自走棋 - SampleScene - ... Unity 6.6 (6000.6.4f1) <DX12>` | **变化**：基线 PID 22016，说明编辑器在切换模型后重启过 |
| Codely Bridge | `tuanjie status` | State `ready`，端口 8906，Editor 6000.6.4f1，stopped/idle，Console 0 error(s) | **变化**：基线端口 7672（重启所致），其余状态一致 |
| tuanjie CLI | 版本提示 | 已安装 1.6.3；公告最新版 1.6.10（基线公告 1.6.5） | 公告版本变化，已安装版本未变，不影响复跑 |

## 2. 设置核验（复跑条件等价性）

| 检查项 | 方法 | 实测结果 |
| --- | --- | --- |
| 切片代码未改动 | 逐个 SHA256 比对 `2D自走棋\Assets\Scripts\*.cs` 与 `project\Assets\Scripts\*.cs` | 7 个脚本全部一致，**0 差异** |
| 场景未改动 | SHA256 比对 `SampleScene.unity` | 一致 |
| 场景组件 | eval 查 `GameBootstrap` 对象及其组件 | `bootstrap=True runner=True` |
| TMP Essentials | 文件 + `AssetDatabase.LoadMainAssetAtPath` | `Assets/TextMesh Pro/Resources/TMP Settings.asset` 存在，`tmpSettings=True` |
| 脚本编译 | eval 查 `PhaseRunner, Assembly-CSharp` 与 `EditorUtility.scriptCompilationFailed` | `typeCompiled=True compileFailed=False` |
| 编辑器模式 | eval 查 `EditorApplication.isPlaying` | False（未处于 Play Mode，可安全进入） |
| 当前场景 | eval 查 `EditorSceneManager.GetActiveScene().path` | `Assets/Scenes/SampleScene.unity` |

## 3. 结论

环境可用、设置与基线等价（仅编辑器重启导致的 PID/端口变化，属进程级差异，不影响切片行为）；编译 0 错误、工作区干净、远程配置正确。允许进入 Play Mode 复跑全量验收。
