# Telegram-115Bot v3.4.8

## 本次更新

### 自动离线任务提示修复

- 仅在确有待提交任务且实际可用配额不足时提示“额度不足”。
- 自动重试达到上限、任务正在运行或处于冷却期时，不再误报额度不足。
- 配额接口失败或返回无效数据时，自动任务会停止提交。
- 空任务列表不再查询配额，避免重复请求和误判。

### 保存路径策略

```yaml
save_strategy: ask_before_save
```

- `ask_before_save`：每次下载前询问保存目录。
- `use_previous_by_default`：默认复用上一次保存目录。

### 离线额度保护

```yaml
offline_protection:
  enable: true
  reserve_quota: 10
  hard_timeout_hours: 24
  retry_cooldown_hours: 12
  max_submit_attempts: 2
```

- `enable`：是否启用离线额度保护。
- `reserve_quota`：预留配额百分比，达到阈值后停止新的自动离线任务。
- `hard_timeout_hours`：任务持续运行超过此时长后视为挂起。
- `retry_cooldown_hours`：挂起任务删除后的重试冷却时间。
- `max_submit_attempts`：每个磁链最多自动提交次数。

保护仅限制自动任务，手动离线不受影响。提交前会检查 115 当前任务列表，相同磁链已存在时直接复用；批量磁力按每批最多 100 条提交。

### `/rl` 离线重试列表

自动重试达到上限时，机器人只发送一次汇总通知。发送 `/rl` 可查看标题、完整磁链和当前提交次数：

- 每页最多显示 5 条，支持上一页和下一页。
- 支持单条重试或忽略，处理后自动刷新当前页。
- 支持当前页重试、当前页忽略、全部重试和全部忽略。
- 批量操作需要二次确认。

“重试”会重置任务，在下一次定时任务中重新提交；“忽略”会永久停止自动提交。忽略记录仍保留在数据库中。

### 115 任务清理优化

- 失败任务和已完成任务分别批量清理。
- 不再清空正在运行的任务。
- 清理已完成任务不会删除已下载的源文件。
- 移除逐条删除大量失败任务的逻辑。

### AV 封面来源迁移

- 优先从 JavBus 提取高清封面 URL。
- JavBus 无结果时，通过内置浏览器回退到 JavDB。
- JavDB 不使用普通 HTTP 请求，降低反爬和 IP 风控风险。
- 图片 URL 直接交给 Telegram，不在本地缓存。
- 两个来源均失败时使用现有 `no_image.png` 兜底。

此次迁移无需新增配置或填写网站地址。

## 升级配置

从旧版本升级时，将以下配置加入当前 `config.yaml`：

```yaml
save_strategy: ask_before_save

offline_protection:
  enable: true
  reserve_quota: 10
  hard_timeout_hours: 24
  retry_cooldown_hours: 12
  max_submit_attempts: 2
```

升级后程序会自动创建或升级 `offline_submission` 状态表。

## 日常使用建议

1. 收到自动重试上限通知后发送 `/rl`。
2. 磁链失效时选择忽略；资源可能暂时无源时选择重试。
3. 找到更好的新磁链时，先忽略旧任务，再手动提交。
4. 不建议无限重置失效磁链，否则仍会消耗离线额度。

返回首页：[[Home]]
