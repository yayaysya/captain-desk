# 船长工作台 · Captain Desk

在 Obsidian 里按项目管理待办和任务卡，把已完成事项归档到日报，再用日报整理周报。数据保存在你的笔记库中，基础功能不需要 API Key。

## 用 BRAT 安装与升级

1. 在 Obsidian 的「设置 → 第三方插件」搜索并启用 [BRAT](https://github.com/TfTHacker/obsidian42-brat)。
2. 打开 BRAT 设置，点 **Add beta plugin**，粘贴 `https://github.com/yayaysya/captain-desk`，选择 **Latest** 并添加。
3. 在第三方插件中确认「船长工作台」已启用。通过命令面板打开「船长工作台」，首次使用点击「初始化并开始使用」。
4. 保持 BRAT 的自动检查更新开启，不要锁定版本。也可以在命令面板运行 BRAT 的检查更新命令。

已有手动安装的用户：先备份笔记库及插件设置，再用 BRAT 添加同一仓库。不要删除原插件目录或配置。切换工作目录不会迁移旧笔记。

## 手动安装

从 [最新版本](https://github.com/yayaysya/captain-desk/releases/latest) 下载 `main.js`、`manifest.json`、`styles.css`，放入库内 `.obsidian/plugins/captain-desk/`，重启 Obsidian 后启用。更新时仅替换这三个文件。

## 数据说明

外部资料目录可留空。AI 周报是可选功能，默认使用 DeepSeek；密钥仅存本机。测试连接仅查询模型列表。生成时会把待办、子任务、备注和当周日报记录发给配置的服务，请先确认内容可以外发。排除项目不会移除日报中的相关内容。

这是安装包仓库，不包含开发源码、个人笔记和本机配置。
