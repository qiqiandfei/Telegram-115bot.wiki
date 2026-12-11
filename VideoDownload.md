# 视频下载
***由于Telegram的机器人接口无法获取20MB以上的附件，所以下载视频需要借助Telegram客户端Session文件***

## v3.5.0 Web 在线登录（推荐）

Web 管理控制台已经内置 Telegram Session 登录流程。

1. 先在配置中心填写 `tg_api_id`、`tg_api_hash` 和 `bot_name`，Bot 凭据修改后重启容器。
2. 打开 Web 控制台的“Telegram 登录”页面。
3. 输入国际格式手机号，例如 `+8613812345678`。
4. 输入 Telegram 收到的验证码。
5. 如果账号启用了两步验证，继续输入两步验证密码。
6. 验证全部成功后会生成 `/config/user_session.session`。
7. 重启容器，使运行中的 Telegram 用户客户端加载新 Session。

验证码和两步验证密码不会写入配置、数据库、审计或运行日志。流程失败或取消不会覆盖已有 Session。页面还可以手动检查当前 Session 有效性；服务启动时会异步检查一次，结果缓存 24 小时。

Web 控制台启用方法见：[[WebConsole]]。

## 获取Telegram客户端Session的方法

以下脚本方式仍可作为离线备用方案。

### 1、申请Telegram API
Telegram API 申请地址: [Telegram Development Platform](https://my.telegram.org/auth)

成功申请后你会得到“tg_api_id”和“tg_api_hash”，并确保配置文件中以下三个参数配置正确：
```yaml
# bot_name
bot_name: "@yourbotname"

# telegram 的api信息
tg_api_id: your_tg_api_id
tg_api_hash: your_tg_api_hash
```

### 2、通过独立脚本获取Session文件
#### 2.1  下载项目中的`create_tg_session_file.py`文件到本地，安装Telethon，Socks依赖
```python
pip install Telethon==1.40.0
pip install PySocks==1.7.1
```
#### 2.2  将第一步获取的“tg_api_id”和“tg_api_hash”填写到脚本中
```python
"""
独立的Telegram Session文件创建脚本
使用方法：
1. 修改下面的 API_ID 和 API_HASH
2. 运行脚本：python create_tg_session_file.py
3. 按照提示输入手机号和验证码
4. 将生成的 user_session.session 文件放到 config 目录
"""

# 请在这里填入你的API配置
# 获取地址：https://my.telegram.org/auth
API_ID = 'your_api_id'  # 替换为你的API ID
API_HASH = 'your_api_hash'  # 替换为你的API Hash

# 配置代理可选
PROXY = {
    'proxy_type': 'socks5',  # 支持 socks5, socks4, http
    'addr': '127.0.0.1',     # 代理地址
    'port': 7890,            # 代理端口
    'username': None,        # 用户名 (如果有)
    'password': None,        # 密码 (如果有)
    'rdns': True             # 是否在代理端解析域名 (建议 True)
}

async def create_telegram_session():
    ......
```

#### 2.3  运行脚本，会提示你输入手机号和验证码，使用Telegram查看消息获取验证码并填入

#### 2.4  成功后会在脚本运行目录生成一个`user_session.session`

### 3、复制`user_session.session`文件到`/config`目录，重启机器人即可

⚠️ ***注意：Session文件有可能过期，当Session文件过期时，请重复上述步骤重新生成Session文件！***
