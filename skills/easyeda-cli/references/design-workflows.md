# 设计与导出

## 工程和原理图

1. 从目标会话读取 `DMT_Project.getCurrentProjectInfo`，找到工程、板、原理图、图页及 PCB。新建工程时先查询 `DMT_Project.createProject` 和 `EDMT_ProjectFileFormat`。本地半离线或离线工程可按当前版本选择 EPRJ3。用 `DMT_Board`、`DMT_Schematic` 和 `DMT_Pcb` 方法核对板与文档的关联。
2. 用 `LIB_Device.search` 查器件，核对 LCSC 编号、封装和封装引脚定义。批量编辑优先查询 `SCH_SourcePrimitiveComponent`、`SCH_SourcePrimitiveWire`、`SCH_SourcePrimitiveAttribute` 和 `SCH_SourcePin`。Source 接口使用显式身份 `projectId`、`schematicName`、`pageName`。以当前 `doc api` 返回的选项对象为准。
3. 用 `SCH_SourcePin.getGeometry` 获取实际引脚位置和方向。走线端点必须精确落在引脚或目标端点上，Source 写入不会自动吸附或合并。使用文档层接口时先打开正确的图页，按需用 `SCH_PrimitiveComponent.getAllPinsByPrimitiveId` 查询实际引脚。放置后以顺序查询、添加、回读的方式验证数量、位号和连接。
4. 原理图坐标单位为 10 mil，Y 轴向上。PCB 坐标单位为 1 mil。API 角度为逆时针正向。文档层修改需要按相关 API 保存。用实际网表核对供电、地、各网络的引脚归属及预期未连接点，再运行 `SCH_Drc.check`。按任务需要输出网表、BOM 或截图。

## 等待对应状态

| 下一步 | 接口 |
| --- | --- |
| 读取创建或打开后的工程树 | `DMT_Project.waitForReady` |
| 操作刚打开的文档标签页 | `DMT_EditorControl.waitForDocumentReady`，传入 `openDocument` 返回的 tab ID |
| Source 写入后读取磁盘文件、交接或关闭文件夹工程 | `SCH_SourceDocument.waitForPersistReady`，传入含 `projectId` 的对象，可用 `getPersistState` 查看进度 |
| Source 写入后读取原理图 DRC、网表、区域查询或渲染 | `SCH_Document.waitForAllDocsConsistent` |

回读刚写的 Source 记录可用对应的 `get` 或 `getGeometry`。持久化与画布重建分别检查。遇到 `PERSIST_TIMEOUT` 可查询进度后在当前版本允许范围内延长等待，`PERSIST_FAILED` 应检查失败原因。云端或非文件夹工程可能返回 `notApplicable`。

## PCB 和制造输出

- 核对原理图与 PCB 关联到同一块板。打开目标 PCB，等待文档就绪后通过 `PCB_Document.importChanges` 同步，再核对元件位号、封装、焊盘网络和网络数。先规划板框、叠层、布局与约束，再布线。查询 `EPCB_LayerId`，确认当前版本的板框层和目标铜层。PCB Source 及 DMT Source 的可用性以本机帮助为准。
- 自动布线是异步作业。从 `PCB_Document.startAutoRouting` 获取作业 ID，用 `getAutoJobStatus` 与 `getAutoJobLog` 查询。等待进入终态后，检查是否完成及有无部分结果，再回读未连接网络，并运行 `PCB_Drc.check` 或当前版本提供的详细检查。CLI 调用超时后按作业 ID 查询，避免重复发起。
- 原理图导出查 `SCH_ManufactureData` 和 `SCH_Netlist`。PCB 导出查 `PCB_ManufactureData`，按请求选择 Gerber、BOM、贴片坐标、STEP 或其他支持格式。用 `SYS_FileSystem.saveFileToFileSystem` 保存并检查返回值，同名文件可能造成保存失败，重复导出可使用新目录。核对输出存在且可读。如交付制造压缩包，核对所需层与钻孔文件。报告实际 DRC 结果及剩余未连接项。

[官方设计示例与 API 索引](https://prodocs.lceda.cn/cn/api/guide/cli.html)
