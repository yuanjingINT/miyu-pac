# miyu-pac

像 shorin-pac 一样搜、装、卸 Miyu 插件：全屏 TUI（上列表、下详情预览）。

## 用法

- `miyu pac [关键词]`：TUI 搜索并安装；Tab 多选、回车看确认页再装
- `miyu pacr [关键词]`：TUI 搜索已装包并卸载
- `miyu pac --plain`：简单选择器（无预览）
- `miyu pac --list [关键词]`：只列出，不安装
- `miyu pac --info <编号>`：查看详情

按键：Tab 多选 · Enter 确认 · Ctrl+R 刷新 · Alt+A 全选 · Shift+↑↓ 滚动预览 · Esc 退出

非终端环境（管道、脚本）下 `miyu pac <关键词>` 只列出匹配结果，不会自动安装；精确编号直接安装。

数据来自官方软件源索引，安装与卸载走 `miyu pkg install/remove`，由核心确认。没有 fzf 时退回编号列表选择。
