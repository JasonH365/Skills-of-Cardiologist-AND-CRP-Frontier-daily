# 本地配置模板（0.9.4）

本模板由技能在首次运行时复制到用户当前工作区：

`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`

该文件只保存在用户本机，**不随技能包分发**，也不应提交到公开仓库。

## 必填字段

- **archive_dir**：用户提供的本地存档目录绝对路径（主要用于可选的 **MNC 追加归档**）。技能不得自行填写示例真实路径；必须由用户明确提供。用户要求仅对话展示时，可跳过本字段。

## 可选字段

- **timezone**：默认 `Asia/Shanghai`。
- **writer_name**：写入者名称，默认取当前执行者名称（归档标注用）。
- **lookback_hours**：X 热点参考窗口（小时），默认按「昨日」简报惯例；医药窗口另见下两项。
- **pharma_window_start**：医药 MNC 采集窗口起始，默认 `previous_day_09:00`（按 timezone）。
- **pharma_window_end**：医药 MNC 采集窗口结束，默认 `today_08:30`（按 timezone）。
- **review_x_handle**：内容审核所监测的 X 账号句柄（不含 `@` 或含 `@` 均可，成稿时统一为 `@句柄`）。示例占位：`example_handle`。**勿**在技能包或默认配置里写入真实姓名、生日、邮箱、机器 ID。
- **extra_watchlist**：用户自定义追加企业，逗号分隔；留空则采用默认 **25 家**（海外 21 + 中资 4，见 @references/watchlist.md）。追加企业仍受三类信息与信源规则约束。
- **mnc_archive**：若与 `archive_dir` 不同，可单独指定 MNC 追加目录；留空则复用 `archive_dir`。
- **mnc_brief_path**：可选，MNC 独立 briefing 文件的目录或路径模式（由用户提供；勿写死本机真实路径）。
- **birthday_solar**：可选，公历生日日期列表（占位，由用户自行填写；格式建议 `MM-DD` 或 `YYYY-MM-DD`，逗号分隔）。**技能包内保持为空。**
- **birthday_lunar**：可选，农历生日配置（占位）。若使用：闰月用非闰月；小月无三十则用该月最后一天。提醒规则：当「今天 + 7 天」等于某条配置日期时，在发出稿写入生日提醒节。**技能包内保持为空，勿填入真实日期。**

## 示例内容（仅示意，路径与句柄需替换；生日字段留空）

```markdown
archive_dir: /path/to/your-archive-folder
timezone: Asia/Shanghai
writer_name: <当前执行者名称>
lookback_hours: 24
pharma_window_start: previous_day_09:00
pharma_window_end: today_08:30
review_x_handle: example_handle
extra_watchlist:
mnc_archive:
mnc_brief_path:
birthday_solar:
birthday_lunar:
```

## 使用规则

1. 每次运行先读取该文件；文件不存在或（在需要写文件时）`archive_dir` 为空，先走首次配置流程。
2. 用户更换目录或审核账号时只更新对应字段，其余保留；用户临时指定输出路径时不改写本文件。
3. 写入前确认目标目录存在；不存在则创建，创建失败时停止并告知用户。不写名为 `sandbox` 的目录。
4. 本技能包**不**把真实生日日期、会员优惠、本机绝对路径写进默认配置或模板必填位；生日仅以用户本地配置中的占位字段为准，且仅在命中时进入发出稿。
