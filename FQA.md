# FQA
## 1、申请不到115AppID怎么办？
答：可以使用access_token和refresh_token！直接在配置文件中设置，效果完全一样！

## 2、明明配置了token但却总是提示无效？
答：token可能没有同步，处理方法有两种：
- 1. 确保配置文件中的token有效，然后删除config文件夹下的“115_tokens.json”，重启机器人
- 2. 直接将获取的token复制到json文件的对应位置，重启机器人

## 3、CloudDrive2是否必须？
答：非必须。CD2用于给下载的电影创建软链，如果不使用此功能可以忽略。

## 4、下载文件被清空？
答：请检查115离线设置中的垃圾文件清理策略，机器人会自动删除小于`less_than`的文件。如经常发现文件意外被删除，可适当减小`less_than`参数。

## 5、是否支持追剧？下载剧集
答：暂不考虑支持，剧集门类繁多不好适配

## 6、为什么 Web 控制台无法启动？
答：请依次检查：
- `web_console.enable` 是否为 `true`
- `web_console.password` 是否已修改，不能使用 `change_this_password`
- `docker-compose.yaml` 是否映射 `8000:8000`
- 修改 Web 主机、端口或密码后是否重新创建了容器

详细步骤见：[[WebConsole]]。

## 7、可以把 8000 端口直接暴露到公网吗？
答：不建议。控制台包含配置修改、任务处理和 Telegram 登录功能，应仅在可信局域网使用。公网访问请使用带认证的 HTTPS 反向代理，并保护好 `/config` 目录。

## 8、Web 配置中心会覆盖原有 YAML 吗？
答：保存前会生成 `config.yaml.bak`；修改涩花策略时还会生成 `crawling_strategy.yaml.bak`。表单未识别的扩展字段会被保留，敏感字段留空也会保留原值。保存前可查看脱敏后的最终 YAML 和修改预览。

## 9、旧的 `sync_time` 配置还能用吗？
答：可以。v3.5.0 仍兼容 `sync_time: "HH:MM"`，但建议迁移为标准 5 位 `cron`。在 Web 配置中心修改 Cron 可立即热重载调度器，无需重启容器。

