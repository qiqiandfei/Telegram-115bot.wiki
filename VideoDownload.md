# 视频下载
***由于Telegram的机器人接口无法获取20MB以上的附件，所以下载视频需要借助Telegram客户端Session文件***

## 获取Telegram客户端Session的方法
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
#### 2.1  下载项目中的`create_tg_session_file.py`文件到本地，安装Telethon依赖
```python
pip install Telethon==1.40.0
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


if os.path.exists('user_session.session'):
    print("Session file already exists.")
else:
    client = TelegramClient('user_session', API_ID, API_HASH)
    if not os.path.exists('user_session.session'):
        print("Session file created failed.")
    else:
        print("Session file created successfully.")
        print("Session file path:", os.path.abspath('user_session.session'))
```

#### 2.3  运行脚本，会提示你输入手机号和验证码，使用Telegram查看消息获取验证码并填入

#### 2.4  成功后会在脚本运行目录生成一个`user_session.session`

### 3、复制`user_session.session`文件到`/config`目录，重启机器人即可

⚠️ ***注意：Session文件有可能过期，当Session文件过期时，请重复上述步骤重新生成Session文件！***