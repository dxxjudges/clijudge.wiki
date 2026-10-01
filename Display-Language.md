# 显示语言

CliJudge 的界面文案由 `data/langs/<名称>.cjl` 语言包（JSON）驱动，当前语言记录在 `config.json` 的 `current_lang`。

## 首次运行

- 首次运行自动配置**内置英文包**（离线可用）
- 若当前语言文件缺失：除 `help` / `displaylang` 外所有命令报错并提示 `clijudge displaylang switch [langname]`（退出码 1）

## 命令

```bash
clijudge displaylang list            # 本地语言列表
clijudge displaylang list --online   # 远端可下载语言
clijudge displaylang switch zh       # 切换（本地没有则自动下载）
clijudge displaylang pull zh         # 拉取/更新语言包但不切换
clijudge displaylang delete zh       # 删除本地语言包
```

```
Local languages:
  en (English) v1.0.0 *
  zh (Chinese) v1.0.0

* = currently active
```

- `switch` 输出 `Switched to language: zh`
- 删除当前语言会先停用（`Deactivated current language.`）再删除
- `pull` 输出 `Downloading language: zh...` / `Updated language: zh`

## 语言包来源

- 远端语言包：GitHub `languages` 分支的 `langs/*.cjl`
- **离线回退**：远端不可达且本地无该包时，`en` 仍可用（内置）
- **Linux 联网下载依赖 `curl`**（未安装会下载失败，可先 `displaylang switch en` 或手动放置 `.cjl` 到 `data/langs/`）

---

返回 [Home](Home) · 相关命令见 [其它模块 · displaylang](Commands-Misc)
