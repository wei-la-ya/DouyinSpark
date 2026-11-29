# DouyinSpark 抖音续火插件

<h4 align = "center">🚧支持OneBot(QQ)、QQ频道、微信、开黑啦、Telegram的抖音续火插件🚧</h4>
<div align="center">
  <a href="https://docs.sayu-bot.com/" target="_blank">安装文档</a> &nbsp; · &nbsp;
  <a href="https://github.com/Genshin-bots/gsuid_core" target="_blank">gsuid_core</a> &nbsp; · &nbsp;
</div>

> 你跟朋友在抖音上已经续了三百多天的火花，但是今天你很忙，没有上抖音跟你朋友续火，时间慢慢来到第二天，你的电话响了，是你朋友，你似乎想起来昨天忘了什么事情了……

## 丨安装提醒

> **注意：该插件为 [早柚核心(gsuid_core)](https://github.com/Genshin-bots/gsuid_core) 的扩展，具体安装方式可参考上方安装文档**
>
> **运行环境要求 Python `3.11+`**

## 使用提醒

由于网页链接具有隐私性，扫码登录抖音账号，添加好友可看到好友名称，更改续火文案，故在群聊内使用dy添加账号，添加好友等隐私命令，会将网页链接发送进对应用户的私聊，若失败则降级为发送qq邮箱，请确保已配置smtp相关配置

> 同一个抖音号重复 `dy添加账号` 不会产生重复账号：按账号自身 uid 识别，直接更新 Cookie（别名、消息模板、已选续火目标保持不变），并自动合并历史遗留的同号重复记录。
> 只有「别名撞车但确实是另一个抖音号」才会提示改名，或改用 `dy修改账号 别名` 更新那个账号。


> 首次使用登录功能前，请确认 Core 的 Web 服务可以被浏览器访问或部署[外置服务](https://github.com/wei-la-ya/douyin-spark-login)并在插件配置内进行填写配置**服务地址**并打开外置服务开关。
>若不是外置服务，则无需打开开关，仅配置自定义地址即可，此插件网页挂载在core的路由上，请确保外部设备可访问core的端点
> 🚧 插件仍在持续完善中 🚧

> ✨ 如果使用有问题或发现有bug，欢迎在 issues 中提出 ✨

## 丨致谢
[算法等参考来源](https://github.com/sisi0318/jumpbyte-bot)
