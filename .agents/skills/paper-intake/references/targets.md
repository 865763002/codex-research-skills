# 入库目标与访问条件

## 飞书

每次入库以用户本次提供的飞书链接为准。从链接和当前授权的读取结果确定 Base、数据表及实际字段。链接只有 Base 而存在多个合理的文献表时，请用户给出表名或带表标识的链接。开始写入前确认该表的读取和写入权限。[飞书官方 CLI](https://github.com/larksuite/cli)

## Zotero

默认写入 Zotero 个人文库。用户指定分类或群组文库时使用该目标，写入前通过 Zotero 技能确认 Connector 选中的目标。已查到的相同版本条目可以补齐本次要求的字段或附件，保留已有分类关系。PDF 使用 Zotero 存储型子附件。

使用 Zotero 10 或以上版本的本地 API 写入时，按官方授权流程操作，并通过同一 Zotero 实例读回验证。存储型附件的文件上传与条目创建均应通过 Zotero 提供的接口。[Zotero 本地 API](https://www.zotero.org/support/dev/web_api/v3/local_api)
