# Web 管理控制台

Telegram-115Bot v3.5.0 内置 Web 管理控制台，与 Telegram 机器人运行在同一个容器中。

## 启用控制台

在 `config.yaml` 中加入或修改：

```yaml
web_console:
  enable: true
  host: 0.0.0.0
  port: 8000
  username: admin
  password: 你的强密码
```

密码至少 10 个字符。控制台遇到示例密码 `change_this_password` 时不会启动。

在 `docker-compose.yaml` 中暴露端口：

```yaml
services:
  115-bot:
    ports:
      - "8000:8000"
```

重新创建容器：

```bash
docker compose up -d --force-recreate
```

访问：

```text
http://服务器地址:8000
```

## 功能页面

| 页面 | 用途 |
| --- | --- |
| 资源概览 | 查看资源总量、完成状态、目录分布、时间趋势和最近资源 |
| 任务中心 | 搜索自动离线任务，查看来源详情并执行重试/忽略 |
| 订阅管理 | 查看订阅状态与完成率，手动运行订阅 |
| 配置中心 | 可视化修改 `config.yaml` 和 `crawling_strategy.yaml` |
| Telegram 登录 | 在线生成和检查 `user_session.session` |
| 操作审计 | 查看 Web 操作历史 |
| 运行日志 | 按级别查看脱敏后的运行日志 |

资源概览、任务状态和订阅数据读取机器人当前使用的 SQLite 数据库；Web 中的重试/忽略操作与 Telegram `/rl` 同步。

## 配置中心保存流程

1. 修改需要的字段。
2. 点击预览，核对脱敏后的最终 YAML。
3. 确认只包含预期的修改项。
4. 保存配置。
5. 如果页面提示“需要重启”，重新创建容器。

保存时的保护措施：

- 敏感字段留空会保留原值。
- Web 密码会转换为 PBKDF2 哈希。
- `config.yaml` 保存前创建 `.bak`。
- `crawling_strategy.yaml` 修改时单独创建 `.bak`。
- 未知 YAML 字段会被保留。
- Cron 保存前会进行表达式校验。

Cron 修改可热重载，Web 主机、端口、用户名、密码、Bot 凭据、Aria2 连接等标记“需重启”的字段必须重启后生效。

## Telegram Session

配置了 `tg_api_id` 和 `tg_api_hash` 后，可在“Telegram 登录”页面完成验证码与两步验证登录。登录成功后生成 `/config/user_session.session`，并需要重启容器加载。

详细流程见：[[VideoDownload]]。

## 健康检查

容器或反向代理可访问无需登录的地址：

```text
http://服务器地址:8000/healthz
```

返回 `ok` 表示内部服务检查正常；返回 `degraded` 时会同时列出不可用组件。

## 安全建议

- 不要直接将 8000 端口暴露到公网。
- 仅绑定可信局域网地址，或使用带认证的 HTTPS 反向代理。
- 首次启用后立即修改管理员密码。
- Web 管理员密码不要与 Telegram 或 115 密码重复。
- 反向代理必须保留 `Host` 和 `X-Forwarded-Host`，确保同源检查正常。
- 敏感外部服务凭据仍会以原值保存在配置文件中，请同时保护 `/config` 的访问权限和备份。

更多更新内容见：[[Update-v3.5.0|v3.5.0 更新说明]]

返回首页：[[Home]]
