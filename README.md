# ROSA — Reformed Orthodoxy Study Assistant

改革宗正统研习助手。帮助你自己读懂圣经，也参与神学研究、默想、思辨与创作。

**[下载 v1.9.25 r19 · 有限保证版](https://github.com/subverse-rosa/rosa-skill/releases/tag/skill-v1.9.25-r19)** · [安装指南](INSTALL.md) · [发行限制](LIMITED-RELEASE-NOTES.md) · [更新记录](CHANGELOG.md) · [使用与贡献条款 / Terms](LICENSE.md)

七个模块可单独使用，也可在自然对话中搭配：查经导师、神学研究、灵修助手、第三空间、神学健身房、讲章架构师、礼仪编排。编辑审稿台、辅助素材库与个人思考工具箱组成创作工具台，参与不同任务。

## 本版整合

- 查经导师默认直接提供小组查经讲义；明确索取带领提示时，可提供组长版或按题号补充提示。
- 讲义手机与打印共用版式，支持 Word 和 Google Docs；主经文全文置顶，并在各分段重列。
- 旁引默认只标经节，选定学者引文就近附简明出处。
- 沿用此前版本：长稿精修、讲章从经文到基督的关联方式、工具宿主支持、`/feedback` 与 NotebookLM 方法挖掘命令。

本版已完成源码、文档与 ZIP 逐文件静态校验；新会话实际生成讲义、Word 渲染及跨宿主行为尚未验证。
本版是有限保证使用版，**不是完整独立验收 PASS**。关键经文、引语、作者归属、版本与定位须依实际来源核对。最后完整独立验收基线为 [v1.9.20](https://github.com/subverse-rosa/rosa-skill/releases/tag/skill-v1.9.20)。

## 开始使用

1. 下载 Release 附件 `rosa-skill-v1.9.25-r19-package.zip`，同时阅读发行限制。
2. 按安装指南导入完整 `rosa/`；升级前备份个人 `references/user_toolbox.md`，替换安装后放回，并重新附加 NotebookLM。
3. 新开对话核对 v1.9.25 r19，从当前任务开始，不必先选择模式。

> 请使用 ROSA。以下是我提供的经文文本：〔贴入经文及译本〕。先提出两个观察问题，暂时不要生成完整教案；需要外部资料时，区分已读来源与尚未核实的内容。

GitHub 自动生成的 Source code ZIP / TAR 不是安装包。包内 candidate／PENDING 为打包时历史标记，有限采用由发行说明记录；不为更换标记重打包。
