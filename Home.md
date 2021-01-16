HEU-Checkin-COVID-19 是一个旨在利用 GitHub Actions 为 HEU 宅家人士每日平安行动打卡提供便利的小项目，使用前请确认自己的健康状况。

这个 Wiki 将会详细介绍此项目的使用方法。让知之甚少的朋友也能自行部署，帮助大家过一个不用早起的寒假。

> **近期校园网络调整引起的打卡失败已经修复，多谢 [@liulu1998](https://github.com/liulu1998) 和 [@amberOoO](https://github.com/amberOoO) 的修改。Python 和 Ruby 版本均已测试可用，保险起见建议您执行多次定时任务防止遗漏。**

> 作者案：没想到 1202 年了，还需要这个项目来搞定平安行动打卡？

## 快速开始

 1. Fork 此仓库
 2. 启用仓库 Actions
 3. 添加 Secrets
 4. 手动执行一次 Action
 5. 起飞

## 慢速开始

你可以选择在本地机器或自己的服务器上部署，也可以白嫖 GitHub Actions 免费提供的机器。

首先需要做的是获取打卡数据 → [部署前的准备](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E9%83%A8%E7%BD%B2%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87)

接下来，

 - 如果你希望白嫖 GitHub Actions → [部署到 Actions](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E9%83%A8%E7%BD%B2%E5%88%B0-Actions)
 - 如果你希望在自己的计算机上部署 → [部署到自有机器](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E9%83%A8%E7%BD%B2%E5%88%B0%E8%87%AA%E6%9C%89%E6%9C%BA%E5%99%A8)

最后为了安心的睡眠，你可能还需要 [启用 SMTP 邮件提醒](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E5%90%AF%E7%94%A8-SMTP-%E9%82%AE%E4%BB%B6%E6%8F%90%E9%86%92) 或者 [启用 Server 酱微信提醒](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E5%90%AF%E7%94%A8-Server-%E9%85%B1%E5%BE%AE%E4%BF%A1%E6%8F%90%E9%86%92) 来通知你打卡的结果。

## Python/Ruby，Server/Actions？

 - Python 版本功能完整，SMTP 邮件提醒和 Server 酱微信提醒开启方便。
 - Ruby 版本只需要帐号密码，但是不支持邮件提醒，Server 酱也只在 Actions 部署时可用。

 + Server（自有机器）部署形式更灵活，调试方便。
 + Actions 部署零开销，配置简单（尤其是 Ruby 版本）

## 仓库结构

 - `/Server` 目录下是服务器或本地部署的文件
 - `/Actions` 目录下是 GitHub Actions 部署的文件

## 叨叨

 - Python by [ZJW](https://zjw1.top/2020/03/10/auto_checkin_during_covid19_and_cas_sso_learning/) / Ruby by [XYenon](https://gist.github.com/XYenon/79317d63e7f769e5bdff5b595d709b65)
 - 建议您使用 Python 版本 GitHub Actions 部署
 - 建议您至少启用邮件提醒和 Server 酱微信提醒之一
 - 如果一次打卡不能安心的话那就多打几次
 - 本项目使用的 Python 版本为 3.x。已知 Python 2.x 会出现错误，不予修复
 - Ruby 版本打卡由于网络连接质量、校园服务器响应等某种问题可能出现失败
 - 如需停止 GitHub Action，请删除仓库或删除 `.github/workerflows` 文件夹下 `.yml` 文件
 - 使用本项目因操作不当导致的平安行动打卡错误责任自负
 - 代码来自 [ZJW](https://zjw1.top) | [XYenon](https://xyenon.bid) | [@liulu1998](https://github.com/liulu1998) | [@amberOoO](https://github.com/amberOoO) | [Monst.x](https://monsterx.cn)

<details><summary>资料和启发</summary><br>

 - [疫情期间自动健康打卡暨 CAS 单点登录认证实践 - SiteForZJW](https://zjw1.top/2020/03/10/auto_checkin_during_covid19_and_cas_sso_learning/)

   Python 打卡代码实现

 - [checkin.rb - Gist · XYenon](https://gist.github.com/XYenon/79317d63e7f769e5bdff5b595d709b65)

   Ruby 打卡代码实现

 - [python - Path in Variable with r' - Stack Overflow](https://stackoverflow.com/questions/28313886/path-in-variable-with-r)

   在 GitHub Actions 中更优雅地引用环境变量

 - [import - Python name 'os' is not defined - Stack Overflow](https://stackoverflow.com/questions/23048129/python-name-os-is-not-defined)

   使用 `os.environ ['']` 前

 - [logging - When to use the different log levels - Stack Overflow](https://stackoverflow.com/questions/2031163/when-to-use-the-different-log-levels)

   规范分级，更优雅地记录执行日志

 - [java - “Expected BEGIN_OBJECT but was STRING at line 1 column 1” - Stack Overflow](https://stackoverflow.com/questions/28418662/expected-begin-object-but-was-string-at-line-1-column-1)

   使用 Secrets 记录表单 json 时注意格式

 - [Prerequisite to run headless chrome in Ubuntu - Medium · Lahiru J Ekanayake](https://medium.com/@ekanayake/prerequisite-to-run-headless-chrome-in-ubuntu-3fbc7a29be1c)

   在 Ubuntu 下使用 headless chrome 需要准备什么

 - [Selenium WebDriver testing on GitHub Actions - Ian Walter, Dev](https://ianwalter.dev/running-selenium-webdriver-tests-using-github-actions/)

   也许能用在 Ruby 的 GitHub Actions 实现上

 - [ianwalter/bff-webdriver/.github/workflows/ci.yml - GitHub](https://github.com/ianwalter/bff-webdriver/blob/master/.github/workflows/ci.yml#L17)

   也许能用在 Ruby 的 GitHub Actions 实现上

 - [ianwalter/puppeteer - GitHub](https://github.com/ianwalter/puppeteer)

   A GitHub Action / Docker image for Puppeteer, the Headless Chrome Node API - 也许能用在 Ruby 的 GitHub Actions 实现上？

 - [Using Watir to run Selenium with Headless Chrome - Medium · Michal Peled](https://medium.com/myheritage-engineering/using-watir-to-run-selenium-with-headless-chrome-ec482b019c12)

   解决 Watir headless chrome 问题

 - [ruby - Watir: get sometimes a Net::ReadTimeout error by launching chrome browser - Stack Overflow](https://stackoverflow.com/questions/47452276/watir-get-sometimes-a-netreadtimeout-error-by-launching-chrome-browser)

   解决 Watir Net::ReadTimeout 报错

</details>