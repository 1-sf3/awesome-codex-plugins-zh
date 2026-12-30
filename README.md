# Awesome Codex Plugins 社区插件市场 · 中文版（轻量版）

上游：https://github.com/hashgraph-online/awesome-codex-plugins

这是上游插件市场的中文清单版：625 个插件的名称、简介、分类已汉化，
插件 ID（name）保持英文原样，与上游市场可共存。

## 轻量版原理

本仓库只放市场清单（`.agents/plugins/marketplace.json`，约 400KB），
不复制插件本体。每条插件的 source 用 `git-subdir` 指向
上游仓库的对应目录（ref 为 main），在 Codex 里点安装时，
插件本体从上游仓库拉取。因此：

- 插件内容始终与上游 main 分支一致，会跟着上游更新；
- 插件自身的界面说明、技能正文仍为上游原文（多为英文），
  中文只在市场清单这一层；
- 每个插件的作者、许可证与归属以上游仓库对应目录为准。

## 添加市场

在 Codex 的「添加市场」里填：

```
https://github.com/1-sf3/awesome-codex-plugins-zh.git
```

Git 引用和稀疏路径留空。或用终端：

```bash
codex plugin marketplace add 1-sf3/awesome-codex-plugins-zh
```

添加后在插件列表里找「社区插件 · 中文版（awesome）」。

## 说明

- 上游清单共 628 条，其中 `textmock` 出现 3 次、`box` 出现 2 次，
  同名条目指向同一插件目录；本清单按 name 去重为 625 条，
  保留与汉化译文对应的那条。
- 上游条目的 icon 是上游仓库内的本地路径，本仓库没有对应文件，
  故清单中未保留 icon 字段。
- 汉化范围与细节见 [汉化说明.md](汉化说明.md)。
