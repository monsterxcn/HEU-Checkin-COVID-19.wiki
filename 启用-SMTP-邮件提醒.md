> 简单邮件传输协议（英语：Simple Mail Transfer Protocol，缩写：SMTP）是一个在互联网上传输电子邮件的标准。

这里介绍如何启用 SMTP 邮件提醒。你如果对此一无所知，也许可以看看如何 [启用 Server 酱微信提醒](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E5%90%AF%E7%94%A8-Server-%E9%85%B1%E5%BE%AE%E4%BF%A1%E6%8F%90%E9%86%92)。

如果你正在使用 Python 版本的代码，那么很幸运，目前邮件提醒只在此版本上可用。

如果你只有一个邮箱帐号，没关系，SMTP 发信人与收信人使用同一帐号亦可。

## 准备工作

使用 SMTP 邮件提醒功能需要在邮件服务提供商处开启帐号的 SMTP 服务，并获取一些 SMTP 配置的信息。

1. 开启邮箱帐号的 SMTP 服务

   开启 SMTP 服务的方式因服务商而异。这里以 QQ 邮箱为例：登陆邮箱网页端后，依次进入 **设置**、**账户**、**POP3/IMAP/SMTP/Exchange/CardDAV/CalDAV服务**，在 **开启服务** 中启用邮箱帐号的 **POP3/SMTP 服务**。

   > 对于 QQ 邮箱，根据此页面的温馨提示「在第三方登录QQ邮箱，可能存在邮件泄露风险，甚至危害 Apple ID 安全，建议使用 QQ 邮箱手机版登录。继续获取授权码登录第三方客户端邮箱」，你需要生成授权码来登陆邮箱 SMTP 服务。注意：授权码只会在生成时显示，关闭生成授权码页面后如果遗忘授权码只能重新生成；授权码只用在 SMTP 服务中，日常的网页登陆依旧使用原密码。

2. 获取本项目所需数据

   你需要获取以下信息：**SMTP 服务器地址**、**SMTP 服务器端口**、**SMTP 发信邮箱**、**SMTP 发信邮箱密码**。这些信息通常会在邮件服务提供商的 _相关文档_ 中注明。 你可以通过搜索「XX邮箱 SMTP」的字眼找到这些文档。

   以 QQ 邮箱为例，[官方文档](https://service.mail.qq.com/cgi-bin/help?id=28&no=167&subtype=1) 中有如下说明：

   > **SMTP 服务器地址**：smtp.qq.com<br />**SMTP 服务器端口**：465或587

   此处给出的两个端口一般使用其中的 `465`。这表明服务器使用 SSL 加密发信，如果文档中给出的端口为 25 你可能需要根据下方 **Python SMTP 的更多细节** 修改对应代码。

   **SMTP 发信邮箱** 使用 QQ 邮箱帐号即可，如 `10000@qq.com` `nick@qq.com`。

   **SMTP 发信邮箱密码** 通常与网页端登陆邮箱帐号的密码相同，但是 QQ 邮箱需要使用第一步中生成的「授权码」。

## 自有机器上启用邮件提醒

`/Server/checkin.py` 文件 149-168 行是使用 Python SMTP 发信的配置，对此处进行一些修改即可：

 - 将 **SMTP 服务器地址**、**SMTP 发信邮箱**、**SMTP 发信邮箱密码** 分别填入 151、152+154、153 行（**SMTP 发信邮箱** 同时填入 152 和 154 行）

 - 155 行为收信邮箱，如果希望将提醒邮件发送至多个邮箱请以数组形式填写，如 `['10000@qq.com', 'alan@163.com', 'bob@gmail.com']`

 - 157、158 行的邮箱帐号仅做显示用，通常情况下是希望用来接收回信的邮件地址，对于本项目大可随意

> 提醒信件的标题和正文已在程序执行时生成，如果您需要自定义信件内容不应该在此处修改。

## Actions 上启用邮件提醒

GitHub Actions 可以根据 workflow 执行情况发送提醒信件，你需要在 GitHub 帐号的 Notifications Settings 中启用。

<details><summary>找不到 Actions 邮件设置？</summary><br>

![启用 Actions 邮件提醒](https://rmt.dogedoge.com/fetch/tingle/storage/notifi.png?w=600&fmt=webp)

</details>

启用此设置后所有 Actions 运行情况都会推送邮件。但是，一般情况下 **即使收到 GitHub Actions 工作流执行成功的信件，也并不能表明打卡成功**。所以作者使用了 **Server 酱微信提醒** 作为替代方案。如果您在使用 Actions 部署，建议 [启用 Server 酱微信提醒](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E5%90%AF%E7%94%A8-Server-%E9%85%B1%E5%BE%AE%E4%BF%A1%E6%8F%90%E9%86%92)。

此外，如果你对项目中使用 Secrets 定义 HEU 网络认证帐号密码的方式十分理解，你完全可以使用类似的办法定义 SMTP 邮件提醒的设置项，修改 `/Actions/checkin.py` 和 `/.github/workflows/python.yml` 两个文件即可在 GitHub Actions 上获得与自有机器部署完全相同的 SMTP 邮件提醒体验。

## Python SMTP 的更多细节

根据是否使用 **SSL 加密发信**，Python 代码中的 SMTP 连接服务器登陆邮箱的写法稍有不同。

 - 一般发信（不推荐）

   ```python
   smtpObj = smtplib.SMTP()
   smtpObj.connect(mail_host, 25)
   smtpObj.login(mail_user,mail_pass)
   smtpObj.sendmail(sender, receivers, message.as_string())
   ```

 - SSL 加密发信

   ```python
   smtpObj = smtplib.SMTP_SSL()
   smtpObj.connect(mail_host, 465)
   smtpObj.login(mail_user,mail_pass)
   smtpObj.sendmail(sender, receivers, message.as_string())
   ```

此外还需注意你使用的 **Python 版本**。根据之前的经验，Python 3.7+ 版本与旧版本 SSL 加密 SMTP 发信的写法稍有不同：

 - Python 3.x 至 3.7 以下版本

   ```python
   smtpObj = smtplib.SMTP_SSL()
   ```

 - Python 3.7 及 3.7 以上版本

   ```python
   smtpObj = smtplib.SMTP_SSL(mail_host)
   ```

如果你安装的 Python **非最新版本** 或 SMTP 服务器不支持 SSL 加密，请根据以上对下面两个文件相应位置稍作修改：

```
/Server/checkin.py    162-165 行
/Actions/checkin.py   156-159 行
```