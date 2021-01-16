这里介绍如何使用 GitHub Actions 部署自动打卡任务。在部署前请先完成 [部署前的准备](https://github.com/monsterxcn/HEU-Checkin-COVID-19/wiki/%E9%83%A8%E7%BD%B2%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87)。

> GitHub Actions 部署与自有机器的部署原理相同，需要的数据也跟部署的版本有关。
> 
> 你可以在 [此处](https://docs.github.com/en/free-pro-team@latest/actions/reference/encrypted-secrets) 了解 GitHub Actions 部署中用到的 Secrets 的安全性。

## Fork 仓库

注册一个 GitHub 帐号，点击右上角的 Fork 按钮，等待一会即可。

## Fork 仓库的设置

### 设置 Secrets

> 经作者测试，GitHub Actions 中 Ruby 版本稳定性不及 Python，所以 GitHub Actions 默认使用的是 Python 版本。这意味着需要用到的数据为 **教务处学生账号**、**教务处密码**、**平安行动表单 `boundFields`** 、**平安行动表单 `formData`**。

在仓库设置 Settings 中找到 Secrets 栏进入，点击 `New repository secret` 添加，`Name` `Value` 按照下表填写相应内容。

   | Name | Value | 是否必需 |
   |:----:|:------|:-------:|
   | SECRET_ID | 2020XXXXXX | 必需 |
   | SECRET_PASS | PASSWORD | 必需 |
   | SECRET_BOUND | fieldCXXXdqszdjtx,......,fieldMQJCRlxfs | 必需 |
   | SECRET_DATA | {"_VAR_EXECUTE_INDEP_ORGANIZE_Name":"XXX学院",......,"_VAR_ENTRY_TAGS":"生活服务"} | 必需 |
   | SECRET_WECHAT | https://sc.ftqq.com/SCU2785xxxxxxxxxxxxxxxxxxxxxxxad.send | 可选 |

Python 版本的一般部署必须新增上表前 4 个 Secret，如果你希望使用 Server 酱微信提醒则需要再添加一个 `SECRET_WECHAT` 的 Secret。

注意：

 - `Name` 的值不区分大小写
 - `Value` 的值不需要使用 `''` `‘’` `""` `“”` 等包围
 - Ruby 版本的一般部署只需要新增上表中前两个 Secret
 - GitHub Actions 部署时没有 SMTP 发信功能

### 启用 Actions

GitHub 仓库默认不启用 Actions，需要手动开启。点击仓库名称下方的 Actions 按钮，在 Actions 页面确认启用。

<details><summary>如何启用 Actions？</summary><br>

![启用 Actions](https://rmt.dogedoge.com/fetch/tingle/storage/actionsoff.png?w=1280&fmt=webp)

</details>

> Fork 产生的仓库可能还存在某些 Actions 限制，若进入 Actions 页面后有「This workflow was disabled manually」或「This scheduled workflow is disabled because scheduled workflows are disabled by default in forks」的字样，点击右侧 `Enable workflow` 按钮继续启用即可。

## 起飞

在 Actions 页面手动运行一次 Actions，如果配置正确此后打卡任务将在北京时间每天上午 7 点执行。

自动打卡时间在 `/.github/workflows/python.yml` 文件第 6 行以 UTC 标准时间的形式定义，你可以自行修改。

<details><summary>如何手动运行 Actions？</summary><br>

![手动运行 Actions](https://rmt.dogedoge.com/fetch/tingle/storage/run.png?w=1280&fmt=webp)

</details>

确认结果正确之后即可安心睡觉啦～