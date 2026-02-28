# WIKI

## 初始Token

第一次启动时 自动生成, 通常直接打印到控制台/日志里。

## 获取必要配置

- **SESSDATA**
- **bili_jct**
- **OID**

| 参数 | 说明 | 获取方式 |
|------|------|----------|
| CSRF Token | B站CSRF凭证 | 登录B站后从Cookie中获取 `bili_jct` |
| SESSDATA | B站会话凭证 | 登录B站后从Cookie中获取 `SESSDATA` |
| OID | 评论目标ID | B站动态或文章的ID |

### ```SESSDATA``` 与 ```bili_jct```

打开登录后的B站网页端 按```F12```打开控制台 找 cookie 或 请求里翻 cookie
<img width="1902" height="965" alt="" src="https://github.com/user-attachments/assets/c0cb86f8-d56b-4395-a5a7-f3eb4acc2d85" />

### ```OID```

oid你可以理解为是 **视频下评论区** / **动态评论区** 等地方的唯一id

我建议你创建个仅自己可见的动态，专门放图片。
<img width="1466" height="940" alt="" src="https://github.com/user-attachments/assets/8c86b06c-18be-4515-a7d9-86d018ddb43a" />

## 帮助

- **忘记Token**: 实在找不到Token了建议删除```config.ini```配置文件，因为配置文件里的铭感信息都是靠Token作为密钥加密的。丢了Token也就没辙了
- **初始Token是多少**: 当缺少```config.ini```配置文件时 也就是第一次启动时 自动生成, 通常直接打印到控制台/日志里。

## 声明
当你使用时及同意了本项目的使用条款: [条款](https://github.com/jacksen168sub/bili-images-uploader/blob/master/TERMS.md)
