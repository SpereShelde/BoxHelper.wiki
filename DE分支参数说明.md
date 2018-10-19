## DE分支文档

### DE分支处于测试期，请帮助反馈各种意想不到的问题，谢谢。

### 温馨提示：使用QB之前请在QB-设置-速度 勾选 “对 µTP 协议进行速度限制” 和 “对传送总开销进行速度限制”! 否则限速可能失效。

cookie 与 主分支一致，本文档介绍 config.json 内的参数

模板：

`{
  "de_config":["deWebUI", "dePasswd", 51200, "small", 1],
  "qb_config":["qbWebUI", "qbSID", 51200, "large", 2],
  "url_size_speed_cli":[
    ["https://tp.m-team.cc/movie.php", 20, -1, "de", -1, 12, false]
  ],
  "cycle":20
}`

de_config 即 Deluge 的相关参数，五个空分别为 1⃣️Deluge 的 webUI 地址，2⃣️Deluge webUI的登录密码，3⃣️Deluge 加载的全部种子体积和的上限（GB）（与QB不同，这里是所有种子，包括非BoxHelper下载的种子），4⃣️达到上限后的删种策略，5⃣️删种的数量。

`可选：slow（上传最慢），add（最早添加），small（最小），large（最大），ratio（分享率最低）`

qb_config 即 qBittorrent 的相关参数，五个空分别为 1⃣️qBittorrent 的 webUI 地址，2⃣️qBittorrent webUI中cookie的sid，3⃣️qBittorrent 中使用BoxHelper加载的全部种子体积和的上限（GB），4⃣️达到上限后的删种策略，5⃣️删种的数量。

`可选：slow（上传最慢），add（最早添加），complete（最早完成），active（最早失活），small（最小），large（最大），ratio（分享率最低）`

url_size_speed_cli 监控页面及相关参数，7空分别为 1⃣️监控的页面，2⃣️种子最小体积（GB，支持浮点数），3⃣️种子最大体积（GB，支持浮点数），4⃣️使用的客户端，目前可选 de 和 qb， 5⃣️下载限速（MB/s），6⃣️上传限速（MB/s），7⃣️是否加载BoxHelper运行之前就存在的Free种。

cycle: 脚本运行周期，单位是秒