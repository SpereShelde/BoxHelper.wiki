config.json 参数说明：
1. urls：您希望监听种子的页面，比如

   "urls":["https://tp.m-team.cc/movie.php", "https://hdchina.org/torrents.php"],
1. isFree：true表示筛选Free、2xFree种，false表示不要求
1. isSticky：true表示筛选置顶种子，false表示不要求
1. min、max：您希望筛选种子的大小范围，单位是 GB，-1为不限制，比如只下载大于 40GB 的种子

   "min":40,

   "max":-1,
1. path：您的pt客户端的“Autoadd”目录

   "path":"/home/root/deluge/watch",
1. cycle：脚本执行周期，单位是分钟。不建议设置过小。

   "cycle":0.5

What is the configures in config.json：
1. urls：the pages you want to listen on.

   "urls":["https://tp.m-team.cc/movie.php", "https://hdchina.org/torrents.php"],
1. isFree：true means to download Free & 2xFree torrents, while false means no limit.
1. isSticky：true means to download Sticky torrents, while false means no limit.
1. min、max：the size range to shift torrents, -1 means unlimited.

   "min":40,

   "max":-1,
1. path：the “Autoadd” watch-dir of your pt client.

   "path":"/home/root/deluge/watch",
1. cycle：the cycle of running BoxHelper, in minutes. Too small value IS NOT recommend.

   "cycle":0.5
