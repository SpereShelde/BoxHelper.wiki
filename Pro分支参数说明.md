## Pro分支文档

### Pro分支处于测试期，请帮助反馈各种意想不到的问题，谢谢。

cookie 与 主分支一致，本文档介绍 config.json 内的参数

webUI: QB Web 控制页面的地址,

sessionID: 上述控制页面的 cookie value,

diskLimit: 通过本脚本下载的（即分类为BoxHelper）种子总大小上限，单位是GB,

actionAfterLimit: 达到上限之后的措施，第一空填要删除的种子数量，第二空为删除策略,

    可选：slow（上传最慢），add（最早添加），complete（最早完成），active（最早失活），small（最小），large（最大），ratio（分享率最低）

runningCycleInSec: 脚本运行周期，单位是秒,

url&speedLimit: 监听的页面，第一空是页面地址，二三四五空分别为 种子大小下限（GB）、种子大小上限（GB）、种子下载限速（MB/s）、种子上传限速（MB/s）
