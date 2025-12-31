# 爬虫

## AV日更
*源：https://javbee.vip*

### 相关配置

```yaml
# 北京时间每天20:00同步最新AV
av_daily_update:
  # 是否开启日更功能
  enable: true
  # 指定每天的同步时间(24h)建议设置为20:00
  sync_time: 20:00
  # 保存目录按需修改
  save_path: /AV/日更
  # 通知我
  notify_me: true
  # 按年月整理，开启后会自动在保存目录创建年月的文件夹
  sort_by_year_month: false
```
如在配置中开启爬虫，则将在每天指定的时间（sync_time）自动爬取当天资源，爬取完成后离线到115的“/AV/日更”目录下。爬取失败的资源将自动保存，在每日的9：00，18：00自动重试。关闭通知只会收到一条汇总通知。如sort_by_year_month设置为true会自动创建年月（202512）文件夹保存，避免单独目录下文件过多。

## 涩花

### 相关配置

```yaml
# 每天凌晨开启爬虫，爬取前一天的数据并离线到115
sehua_spider:
  # 是否开启涩花爬虫
  enable: false
  # 指定每天的同步时间(24h)建议设置为03:00
  # 默认同步前一天的数据，建议3点开更，避开凌晨高峰
  # 如频繁触发CF盾，建议将时间改成白天，白天成功率更高
  sync_time: 03:00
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
如在配置中开启爬虫，则将在每天指定的时间（sync_time）自动按配置的版块爬取前一天资源，爬取完成后离线到115的指定目录。爬取失败的资源将自动保存，在每日的9：00，18：00自动重试。关闭通知只会收到一条汇总通知。如sort_by_year_month设置为true会自动创建年月（202512）文件夹保存，避免单独目录下文件过多。

### 爬取策略

创建一个名为`crawling_strategy.yaml`的爬取策略配置文件，并复制到`/config`目录下即可生效。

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

返回首页：[[Home]]