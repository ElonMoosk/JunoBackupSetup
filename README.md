# Juno Save Auto Backup · 存档自动备份

为 Windows 版 **Juno: New Origins / SimpleRockets 2** 定期保存整个 `UserData` 文件夹。改造载具、调整模组或更新游戏前，也可以手动留一份快照。误删设计或存档损坏时，可以从较早的备份中找回文件。

[下载安装器](https://github.com/ElonMoosk/JunoBackupSetup/releases/latest/download/JunoBackupSetup.exe) · [版本记录](https://github.com/ElonMoosk/JunoBackupSetup/releases)

![主窗口示例](preview.png)

## 第一次使用

1. 先运行一次游戏，再下载并打开 `JunoBackupSetup.exe`。默认安装在当前用户的程序目录。升级时会保留现有设置。
2. 启动后检查窗口里的源目录和备份目录。默认源目录是 `%USERPROFILE%\AppData\LocalLow\Jundroo\SimpleRockets 2\UserData`。新安装通常会将备份保存到 `D:\JunoSaveBackup`。如果 D 盘不可用，安装器会尝试使用 `%USERPROFILE%\JunoSaveBackup`。
3. 没有备份时，程序会自动创建第一份。也可点击“立即备份”，再点“打开备份目录”确认结果。
4. 默认每 30 分钟备份一次，最多保留 42 份。可选间隔为 1 至 60 分钟，保留数量为 1 至 42 份。每份都是完整副本，请为备份盘预留足够空间。

关闭窗口后工具会留在系统托盘。要暂停计时，请点击“停止”。要完全关闭，请使用“退出”。支持 16 种界面语言。

## 如何找回文件

1. 退出游戏并暂停备份。先把当前 `UserData` 另存一份。
2. 打开备份目录。各版本放在 `UserData_001` 等子目录里，可查看其中的 `_JunoBackupInfo.txt` 确认备份时间。
3. 找回单个载具时，从备份的 `CraftDesigns` 子目录复制相应 XML 到游戏对应目录。恢复整个存档时，将选定版本的内容复制回 `UserData`，跳过备份说明文件。注意避免多套一层编号目录。
4. 启动游戏确认恢复结果，再恢复定时备份。

达到数量上限后，桌面程序会先询问是否轮换。确认后会淘汰最早的版本。降低保留数量前，请先把长期需要的副本移出备份目录。卸载程序会保留备份文件。

## English

Juno Save Auto Backup saves full copies of the Windows game's `UserData` folder. Use scheduled backups while building, or make a manual snapshot before a game update or a major edit.

1. Run the game once, then [download and run the installer](https://github.com/ElonMoosk/JunoBackupSetup/releases/latest/download/JunoBackupSetup.exe). Existing settings survive an upgrade.
2. Check the source and destination shown in the window. New installations normally use `D:\JunoSaveBackup`, with a fallback to `%USERPROFILE%\JunoSaveBackup` when needed.
3. The first backup starts automatically when no copies exist. The default interval is 30 minutes and the default limit is 42 copies. Choose 1–60 minutes and 1–42 versions. Each version needs space for a full copy.
4. Closing the window leaves the timer in the system tray. Use **Stop** to pause or **Exit** to close the program. The desktop app asks before rotating out the oldest copy. Archive important versions separately before lowering the limit.

To recover files, exit the game, pause backups and set aside a copy of your current data. Check `_JunoBackupInfo.txt` inside each numbered folder to choose a version. Copy the desired craft XML from `CraftDesigns`, or restore the folder contents to `UserData` without the metadata file. Check the result in the game before resuming backups. Uninstalling the utility leaves the backup folders in place.

Independent community tool for Windows. Not affiliated with Jundroo.
