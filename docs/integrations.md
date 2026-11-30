# 飞书与 Zotero 接入

[`$paper-intake`](../.agents/skills/paper-intake/SKILL.md)可以把同一份已核对的论文书目登记到飞书和 Zotero。也可以在请求里指定只处理其中一个目标。

## 飞书多维表格

1. 使用已授权的飞书连接，或按官方说明配置飞书 CLI 并登录有目标数据表访问权的账号。登记条目需要读取表结构、查找现有记录和写入记录的权限。[飞书官方 CLI](https://github.com/larksuite/cli)
2. 每次入库提供本次目标链接。链接如果只定位到 Base，而 Base 里有多个可能的论文表，请同时给出表名或包含 `table` 参数的链接。
3. 技能先按 DOI 查重，再按目标表已有的列和字段类型填写。已有匹配时，补齐本次任务涉及的字段。

## Zotero

1. 启动 Zotero Desktop，在高级设置中启用本地 API。默认使用个人文库，目标是某个分类或群组时，请在请求中指定。Connector 可用于导入条目，修改已有条目或保存子笔记需要具备对应能力的写入接口。Zotero 10+ 的本地写入遵循 Zotero 的授权流程。[Zotero 本地 API](https://www.zotero.org/support/dev/web_api/v3/local_api)
2. 技能优先复用同一 DOI 和版本的已有条目。核实全文后，将 PDF 保存为该条目下的附件，并检查本地文件是否可读。全文暂时不可访问时，条目状态会标为待补 PDF。[Zotero 附件说明](https://www.zotero.org/support/attaching_files)
3. 用 [`$paper-reading`](../.agents/skills/paper-reading/SKILL.md) 整理 Zotero 已有论文。可以提供 DOI、条目键或分类路径。默认生成解读和拟更新字段，明确要求写回时才更新指定的字段、子笔记和标签。

```text
$research 论文入库，DOI 是 <DOI>，本次飞书链接是 <链接>，Zotero 分类是 <分类名称>。
```

入库完成后，可按飞书记录、Zotero 条目和 PDF 附件分别核对状态。
