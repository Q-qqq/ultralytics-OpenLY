# 发版与打 Tag

发一个版本时，版本号、版本说明和 git tag 必须一起改完再提交。当前版本以 `openly/share/version.py` 为准。

总览见 [项目架构](architecture.md)。版本号在共享层的位置见 [共享层](modules/share.md)。

## 版本号规则

- 格式遵循 SemVer：`MAJOR.MINOR.PATCH`，例如 `2.1.1`。
- 预发布可写 `2.2.0-beta.1`。写入 Windows 版本资源时只保留数字部分。
- git tag 使用 `v` 前缀：版本 `2.1.1` 对应 tag `v2.1.1`。
- 已有 tag：`v2.0.0`、`v2.1.0`、`v2.1.1`。下一号在此基础上递增，不要跳回已经发布过的号。

主版本用于不兼容的数据或流程变化；次版本用于向后兼容的功能；修订号用于兼容的修复和小改进。

## 需要改的文件

| 文件 | 改什么 |
|---|---|
| `openly/share/version.py` | `__version__`，这是唯一手改的版本源 |
| `README.md` | 「当前版本」一行 |
| `TAGHISTORY.md` | 在顶部追加本版本说明 |
| `docs/architecture.md` | 「当前版本」 |
| `docs/release.md` | 「已有 tag」列表 |
| `installer/version_info.txt` | 由脚本生成，已加入 `.gitignore`，不要手改、不必提交 |

`tools/gen_version_info.py` 从 `version.py` 生成 `installer/version_info.txt`。PyInstaller 打包时会再生成一次；Inno Setup 从 `OpenLY.exe` 读取版本，安装脚本里不用手写版本号。

窗口标题、启动日志、`AppSettings` / 实验设置里记录的软件版本都读 `__version__`，不要在别处再写一份。

## 打 Tag 流程

在准备发版的分支上操作，工作区先干净（或只包含本次发版改动）。

1. 确认上一 tag 之后的提交，整理本版本的新增、优化和修复。
2. 改 `openly/share/version.py` 的 `__version__`。
3. 同步 `README.md`、`docs/architecture.md`、`docs/release.md` 里的版本号。
4. 在 `TAGHISTORY.md` 顶部追加本版本说明，写清日期和相对上一版本的变化。
5. 生成版本资源并核对：

```bash
python tools/gen_version_info.py
```

确认输出里的 `version=` 与 `__version__` 一致，且 `installer/version_info.txt` 中的 `FileVersion` / `ProductVersion` 已更新。

6. 提交上述文件。提交说明写清版本号，例如：`发布 2.1.1：同步版本号、版本说明和打 tag 流程`。
7. 打附注 tag，说明与 `TAGHISTORY.md` 该版本的摘要一致：

```bash
git tag -a v2.1.1 -m "v2.1.1: 一句话说明本版本的主要变化。"
```

8. 核对：

```bash
git status
git log -1 --oneline
git show v2.1.1 --no-patch
```

`__version__`、README、文档、`TAGHISTORY.md` 和 tag 名中的数字必须相同。

9. 需要同步到远程时再推送提交和 tag：

```bash
git push origin HEAD
git push origin v2.1.1
```

未明确要求推送时，只在本地提交并打 tag。

## 版本说明怎么写

`TAGHISTORY.md` 每个版本一块，包含：

- 标题：`vX.Y.Z（YYYY-MM-DD）`
- 一两句相对上一版本的概述
- 按新增、优化、修复列出用户能感知的变化

tag 附注用一行：`vX.Y.Z: 概述。` 与历史 tag `v2.0.0`、`v2.1.0` 的写法保持一致。

## 不要做的事

- 不要只改 tag、不改 `version.py`，也不要只改 `version.py`、不写 `TAGHISTORY.md`。
- 不要手改 `installer/version_info.txt`。
- 不要移动或覆盖已经推到远程的 tag。发错了就打下一号修订版本。
- 不要在功能还没提交时先打 tag。
