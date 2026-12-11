# 爬虫

## AV日更
*源：https://javbee.vip*

### 相关配置

```yaml
# 北京时间每天20:00同步最新AV
av_daily_update:
  # 是否开启日更功能
  enable: true
  # 标准 5 位 Cron（分 时 日 月 星期）
  cron: "0 20 * * *"
  # 保存目录按需修改
  save_path: /AV/日更
  # 通知我
  notify_me: true
  # 按年月整理，开启后会自动在保存目录创建年月的文件夹
  sort_by_year_month: false
```
如在配置中开启爬虫，则按照 `cron` 自动爬取当天资源，爬取完成后离线到115的“/AV/日更”目录下。爬取失败的资源将自动保存，在每日的9：00，18：00自动重试。关闭通知只会收到一条汇总通知。如 `sort_by_year_month` 设置为 `true`，会自动创建年月（202512）文件夹保存，避免单独目录下文件过多。

旧配置中的 `sync_time: "20:00"` 仍兼容。在 Web 配置中心修改 `cron` 后会自动热重载调度器。

## 涩花

### 相关配置

```yaml
# 每天凌晨开启爬虫，爬取前一天的数据并离线到115
sehua_spider:
  # 是否开启涩花爬虫
  enable: false
  # 标准 5 位 Cron（分 时 日 月 星期）；每天 03:00
  # 默认同步前一天的数据，建议3点开更，避开凌晨高峰
  # 如频繁触发CF盾，建议将时间改成白天，白天成功率更高
  cron: "0 3 * * *"
  # BaseUrl
  # 涩花地址，建议填临时地址，速度快~
  # 留空默认永久地址 www.sehuatang.net; www.sehuatang.org
  base_url: wtzs1.q28qe.net
  # 支持爬取版块["国产原创", "亚洲无码原创", "亚洲有码原创", "高清中文字幕", "素人有码系列","4K原版","VR视频区","欧美无码"]
  # 至少填一个
  sections:
    - name: 国产原创
      save_path: /AV/涩花/国产原创
#    - name: 亚洲无码原创
#      save_path: /AV/涩花/亚洲无码原创
#    - name: 亚洲有码原创
#      save_path: /AV/涩花/亚洲有码原创
#    - name: 高清中文字幕
#      save_path: /AV/涩花/高清中文字幕
#    - name: 素人有码系列
#      save_path: /AV/涩花/素人有码
#    - name: 4K原版
#      save_path: /AV/涩花/4K原版
#    - name: VR视频区
#      save_path: /AV/涩花/VR视频区
#    - name: 欧美无码
#      save_path: /AV/涩花/欧美无码

  # 通知我
  notify_me: true
  # 按年月整理，开启后会自动在保存目录创建年月的文件夹
  sort_by_year_month: false
```
如在配置中开启爬虫，则按照 `cron` 自动按配置的版块爬取前一天资源，爬取完成后离线到115的指定目录。爬取失败的资源将自动保存，在每日的9：00，18：00自动重试。关闭通知只会收到一条汇总通知。如 `sort_by_year_month` 设置为 `true`，会自动创建年月（202512）文件夹保存，避免单独目录下文件过多。

### 爬取策略

v3.5.0 开始可以直接在 Web 控制台的“配置中心 → 涩花 Spider → 标题过滤与分类策略”中管理规则。也可以继续手工创建 `/config/crawling_strategy.yaml`。

Web 保存时会校验正则表达式，并自动创建 `crawling_strategy.yaml.bak`。

该策略文件有两个功能
 - 功能1：通过正则匹配标题，过滤掉不想要的资源，实现精准抓取
 - 功能2：通过正则匹配标题，将满足规则的资源单独指定保存目录，便于分类

**功能1配置示例：**

以下规则会只抓取【高清中文字幕】版块下，所有【无码字幕】和【无码破解】的作品并指定保存目录（目录留空则默认保存到版块目录），不满足规则的作品将放弃抓取！
```yaml
title_regular:
    # 版块名称
  - section_name: 高清中文字幕
    # 策略名称
    strategy_name: 无码字幕
    # 正则表达式
    pattern: "无码字幕"
    # 指定保存目录用于分类，如果留空默认保存到版块目录
    specify_save_path: /AV/涩花/无码字幕
  - section_name: 高清中文字幕
    strategy_name: 无码破解
    pattern: "无码破解"
    specify_save_path: /AV/涩花/无码破解
```


**功能2配置示例：**

以下规则会爬取【亚洲无码原创】版块下的所有作品。其中[FC2]系列会保存到指定目录，其余作品保存到版块默认目录！
```yaml
title_regular:
    # 版块名称
  - section_name: 亚洲无码原创
    # 策略名称
    strategy_name: FC2素人
    # 正则表达式
    pattern: 'FC2PPV-+\d+'
    # 指定保存目录用于分类，如果留空默认保存到版块目录
    specify_save_path: /新增小姐姐/FC2素人
  - section_name: 亚洲无码原创
    strategy_name: 其他
    pattern: ".+"
    specify_save_path:
```

## Cron 格式

5 位 Cron 的顺序为“分 时 日 月 星期”：

```text
0 20 * * *       # 每天 20:00
5 0 * * *        # 每天 00:05
30 3 * * 1,4     # 每周一、周四 03:30
0 3 1,15 * *     # 每月 1 日、15 日 03:00
```

Web 配置中心会在保存前检查表达式是否合法；`sync_time: "HH:MM"` 旧格式仍兼容。

返回首页：[[Home]]
