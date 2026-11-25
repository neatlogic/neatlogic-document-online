# 在线帮助文档
下面以“模型管理”为例，讲解维护文档的基本规则。

## 维护路径
所有文档所在路径：<br>
..\neatlogic-document-online\src\main\resources\neatlogic\resources\documentonline\zh

一个模块对应一个文件目录，如配置管理模块的文档都在“3.配置管理”的目录下。
![](src/main/resources/neatlogic/resources/documentonline/zh/100.系统配置/README_IMAGES/模块目录.png)

## 文档和附件
每个模块下面会有文档的分类目录，比如目录“模块管理”，目录下包含了帮助文档和引用图片目录，说明如下。

- 帮助文档是markdown类型文件
- 同级别的目录和帮助文档命名时，可以用“数字+.”作为前缀，控制排序，
- 文档和图片目录同级
- 图片命名规范，“帮助文档名称_后缀”，示例如下
  ![](src/main/resources/neatlogic/resources/documentonline/zh/100.系统配置/README_IMAGES/附件命名规范.png)

## 页面帮助映射

在 [documentonline-mapping.json](src/main/resources/neatlogic/resources/documentonline/documentonline-mapping.json) 中维护页面和文档的对应关系。填写模块的 `MODULEID`、前端路由的 `name` 和文档包内的 Markdown 路径。

```json
{
  "moduleGroup": "cmdb",
  "menu": "discovery-data",
  "filePath": "neatlogic/resources/documentonline/zh/3.配置管理/数据采集/3.网络设备采集&巡检.md"
}
```

一个路由关联多篇文档时，可给其中一篇加 `"primary": true`，让问号直接打开该文档。同一语言、模块和路由只声明一个主文档，并填写完整的 Markdown 路径及具体路由名。需要定位到章节时填写 `anchorPoint`。映射随文档 JAR 发布。
