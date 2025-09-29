## ++++++++++++++！！！使用前必看！！！+++++++++++++++
***v2.3.7版本以后不在支持Cookie的方式接入115，请自行申请appid！如无法申请成功，请参考配置文件，填写access_token和refresh_token否则机器人将无法运行！***
## ++++++++++++++！！！使用前必看！！！+++++++++++++++

# 快速开始

推荐使用Docker运行本项目。按照以下步骤，5分钟内即可完成部署。

## 1. Docker部署

### 方式一：docker-compose（推荐）

创建 `docker-compose.yml` 文件：

```yaml
version: '3.8'
services:
  115-bot:
    container_name: tg-bot-115
    environment:
      TZ: Asia/Shanghai
      # 填写代理如果需要的话
      # HTTP_PROXY: http://your_http_proxy:proxy_port
      # HTTPS_PROXY: http://your_https_proxy:proxy_port
      # NO_PROXY: localhost,127.0.0.1,::1  # 根据实际需要添加其他不需代理的地址
    image: qiqiandfei/115-bot:latest
    restart: unless-stopped
    volumes:
      - /to/your/path/config:/config              # 配置目录
      - /to/your/path/tmp:/tmp                    # 临时目录
      - /to/your/path/media:/media                # 媒体目录
      - /to/your/path/CloudNAS:/CloudNAS:rslave   # CloudDrive2挂载目录
```

### 方式二：docker run

```bash
docker run -d \
  --name tg-bot-115 \
  --restart unless-stopped \
  -e TZ=Asia/Shanghai \
  -v /path/to/config:/config \
  -v /path/to/tmp:/tmp \
  -v /path/to/media:/media \
  -v /path/to/CloudNAS:/CloudNAS:rslave \
  qiqiandfei/115-bot:latest
```

## 2. 配置文件

在 `/config` 目录下创建 `config.yaml` 文件，按需修改以下配置：

```yaml
# Telegram-115Bot配置文件, 请检查所有必填项目，如不填会影响机器人正常运行

############################################日志设置######################################
# log_level （必填）
# 日志级别: debug|info|warning|error|critical
log_level: info

############################################Telegram设置##################################
# bot token （必填）
# 机器人唯一Token，如果没有请找@BotFather创建
bot_token: your_bot_token

# allowed_user （必填）
# 授权可以使用该bot的user_id，可以通过@getidsbot获取
allowed_user: your_user_id

# 机器人名称 例如：@your_bot_name 
bote_name: "@your_bot_name"

# telegram 的api信息 
tg_api_id: your_tg_api_id
tg_api_hash: your_tg_api_hash

############################################115开放平台##################################
# 115_app_id 
# 申请地址https://open.115.com/
# 如已填写115_app_id, access_token,refresh_token可留空！
115_app_id: your_115_app_id

# 如没有115_app_id，请填写access_token和refresh_token！
# 115_app_id和token不能同时为空！！！
access_token: your_access_token
refresh_token: your_refresh_token

#############################################115离线下载设置#############################
# 下载完成后自动删除文件夹中的广告文件
clean_policy:
  # 是否开启自动清理 on: 开启 off: 关闭
  switch: "on"
  # 文件小于设置值则自动删除单位K,M,G
  less_than: 400M

# 设置分类文件夹
category_folder:
  # 电影下的分类目录
  - name: movies
    display_name: 电影
    path_map:
      - name: 外语电影
        path: /影视/电影/外语电影
      - name: 华语电影
        path: /影视/电影/华语电影
      - name: 动画电影
        path: /影视/电影/动画电影
  # AV
  - name: av
    display_name: AV
    path_map:
      - name: 码の谜
        path: /AV/有码
      - name: 祼の真
        path: /AV/无码

#############################################AV日更###################################
av_daily_update:
  # 是否开启日更功能
  enable: true
  # 离线到115的保存路径
  save_path: /AV/日更
  # 通知我
  notify_me: true

#############################################涩花Spider##################################
sehua_spider:
  # 是否开启涩花爬虫
  enable: true
  # BaseUrl（留空默认永久地址）
  base_url: wtzs1.q28qe.net
  # 支持爬取版块["国产原创", "亚洲无码原创", "亚洲有码原创", "高清中文字幕"]
  # 至少填一个
  sections:
    - name: 国产原创
      save_path: /AV/涩花/国产原创
  #  - name: 亚洲无码原创
  #    save_path: /AV/涩花/亚洲无码原创
  #  - name: 亚洲有码原创
  #    save_path: /AV/涩花/亚洲有码原创
  #  - name: 高清中文字幕
  #    save_path: /AV/涩花/高清中文字幕
  # 通知我
  notify_me: true
  
#############################################软链接设置####################################
# strm可以极大地减小请求115的次数避免风控，建议开启
create_strm: true
# CloudDrive2 挂载115的根目录
mount_root: /CloudNAS/115
# 软链接根目录，软链接目录可以看成是115挂载目录的镜像
strm_root: /media/115

#############################################EMBY设置####################################
# EmbyServer地址 格式 http(s)://ip(域名):端口
emby_server: http://your_emby_server:8096
# Emby APIkey  Emby-->API秘钥-->新建
api_key: your_api_key

#############################################电影订阅####################################
# 自动订阅https://nullbr.online/上的资源
x_app_id: your_app_id
x_api_key: your_api_key
# 订阅条件
sub_condition:
  zh_cn: true
  dolby_vision: false
  resolution_priority:
    - 2106
    - 1080
###########################################Aria2########################################
# 设置Aria2可选择将离线的影片推送到Aria2
# 默认关闭
aria2:
  # 是否启用
  enable: false
  # 指定设备名称, 例如“我的群晖”，“我的飞牛”
  device_name: 我的飞牛
  # Arai2地址 http(s)://your_aria2_host
  host: http://your_aria2_host
  # Aria2 RPC端口
  port: 6800
  # Aria2 密钥
  rpc_secret: your_aria2_rpc_secret
  # 下载目录 (Aari2容器中的下载位置)
  dowload_path: "/Downloads"
```

## 3. 启动服务

```bash
# 使用docker-compose启动
docker-compose up -d

# 或使用docker启动（如果用的docker run方式）
# 服务已在第一步启动
```

## 4. 验证部署

1. 查看容器状态：`docker ps`
2. 查看日志：`docker logs tg-bot-115`
3. 在Telegram中发送 `/start` 测试机器人

## 注意事项

- 确保宿主机路径权限正确
- 必填配置项务必填写，否则影响正常运行
- CloudDrive2挂载目录根据实际情况调整
- 配置修改后记得执行 `/reload` 命令重新加载

## 相关链接

- 命令说明：[[Commands]]
- 爬虫功能：[[Spiders]]

返回首页：[[Home]]
