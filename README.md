# 0523-scum-mods

[0523专属Mod安装器](https://github.com/Gcq0523/0523-scum-mods/releases/latest) 的在线模组源，使用 GitHub Releases 维护公开模组库。

## 玩家

使用 v2.2.0 或更新版本的「0523专属Mod安装器」玩家包。解锁后程序会自动读取官方在线模组库：

```text
https://github.com/Gcq0523/0523-scum-mods/releases/latest/download/manifest.json
```

只下载新增或内容变化的模组，并校验 SHA-256。网络不可用时会沿用上次缓存的清单与模组。

玩家版还会自动尝试配置 Steam 启动参数 `-fileopenlog -nobattleye`，并提供“一键清除所有 Mod”来清理游戏中的全部 Mod（含手动安装的外部 Mod）。玩家界面不会显示仓库地址或上传信息。

## 发布者

在发布者工具的「维护者工具箱」中添加、编辑真实模组后，点击「发布到 GitHub…」。程序会先上传新增或变化的模组和清单到草稿 Release，全部完成后再发布为 latest。玩家不需要更换安装器。

- 上传令牌只保存在发布者本机，不会提交到本仓库，也不会进入玩家版。
- 每个 Release 附件必须小于 2 GiB。
- 不要删除被未变化模组引用的历史 Release。
- 当前在线清单由发布者工具自动生成，请勿手动修改 `manifest.json`。
