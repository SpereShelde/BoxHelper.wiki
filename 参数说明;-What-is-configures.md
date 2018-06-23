config.json 参数说明：
1. urls：您希望监听种子的页面，比如

   "urls":["https://tp.m-team.cc/movie.php", "https://hdchina.org/torrents.php"],
1. isFree：true表示筛选Free、2xFree种，false表示不要求
1. isSticky：true表示筛选置顶种子，false表示不要求
1. min、max：您希望筛选种子的大小范围，单位是 GB，-1为不限制
1. path：您的pt客户端的“Autoadd”目录
1. diskLimit：您预设的磁盘实际占用空间上限，单位是 %，只支持整数，-1为不限制。比如 95，意为实际占用空间达95%后停止工作。
1. [withEmailNotification 分支] email：您预设的邮件通知接收地址，当磁盘实际占用空间达到上限后发送邮件提醒，空 为不通知。
1. [withEmailNotification 分支] sendgridKey：您可以使用自己的 sendgrid API key 来完成发送邮件的工作，空 为使用默认 key。
1. cycle：脚本执行周期，单位是分钟。不建议设置过小。
---

What is the configures in config.json：
1. urls：the pages you want to listen on, for example:

   "urls":["https://tp.m-team.cc/movie.php", "https://hdchina.org/torrents.php"],
1. isFree：true means to download Free & 2xFree torrents, while false means no limit.
1. isSticky：true means to download Sticky torrents, while false means no limit.
1. min、max：the size range to shift torrents, in GBs, -1 means unlimited.
1. path：the “Autoadd” watch-dir of your pt client.
1. diskLimit: the limit of actual disk space used, in percentile(%), only accept integer, -1 means no limit. For example, 95 mans when disk space used reach 95%, BoxHelper will exit.
1. [withEmailNotification branch] email：when disk space used reach the limit, BoxHelper will send an email to this address for notification, empty means DO NOT SEND EMAIL.
1. [withEmailNotification branch] sendgridKey：you can use your own sendgrid API key to send email, empty means to use default key.
1. cycle：the cycle of running BoxHelper, in minutes. Too small value IS NOT recommend.
