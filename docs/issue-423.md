# 科技爱好者周刊（第 423 期）：密码学发生了什么事

这里记录每周值得分享的科技内容，周五发布。

本杂志[开源](https://github.com/ruanyf/weekly)，欢迎[投稿](https://github.com/ruanyf/weekly/issues)。另有[《谁在招人》](https://github.com/ruanyf/weekly/issues/14058)服务，发布程序员招聘信息。合作请[邮件联系](mailto:yifeng.ruan@gmail.com)（yifeng.ruan@gmail.com）。

## 封面图

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120904.webp)

浙江台州的永宁塔桥是一个步行桥，跨过主干道，连接商业区和滨江休闲区，两个巨大的钢棚遮住了悬挂斜拉索的桥塔。（[via](https://www.gooood.cn/yongning-tower-bridge-by-original-design-studio-tjad.htm)）

## 密码学发生了什么事

本周的头条新闻是，AI 模型破解了加密算法。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120907.webp)

加密是互联网通信和数字经济的基础，一旦被破解，后果不堪设想。可想而知，这件事引发了多大的震动和混乱。

问题是，破解的细节语焉不详，各方都不愿多说。到底进展到了哪一步，有多大的破坏性，完整的信息恐怕只有美国国家安全局 NSA 掌握。

目前，唯一公开的、确定的文件是 NSA 发布的一份公告，明确要求互联网行业立即加快向后量子密码过渡。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120908.webp)

这份公告的言下之意就是，当前主流的加密算法已经不安全了。发布当天，比特币为首的加密货币，就出现了大跌，毕竟它们建立在加密算法之上，一旦算法被破解，所有价值都会归零。

关于这件事，我看了不少文章，觉得还是美国数学家约翰·D·库克博士的[分析](https://www.johndcook.com/blog/2026/12/05/dlp-attack/)比较靠谱，从中可以了解一些具体情况。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120909.webp)

下面，根据他的文章，我用自己的语言梳理一下整个事件。

1、

目前，主流的密钥算法有两种：椭圆曲线加密和 RSA 加密。

本次事件，仅仅是发现椭圆曲线加密的一个漏洞，不涉及 RSA 加密。

2、

这个漏洞将 N 位椭圆曲线密钥的安全性**从 N/2 位降低到 N/3 位**。

举例来说，目前广泛使用的 P-256 加密，它的安全性位数实际是128位（256/2），但这次的算法可以将它的安全性位数降到了85位（256/3）。

3、

降低安全性位数，意味着什么？

位数每增加一位，破解所需的计算量就要翻倍。

暴力破解一个128位的系统，实际上是不可能的。有人计算过，破解所耗费的能量，足以将地球上所有的水煮沸。

反过来，位数每减少一位，破解所需的计算量就是原来的一半。安全性降到85位，意味着暴力破解所需的计算量，将下降几十个数量级。

破解一个 P-256 密钥，原来要煮开地球上所有的水，现在降到只需煮开一个湖泊。这依然是巨大的能量消耗，但已经有可能做到。

4、

这里补充一个趣味小知识。

相比椭圆曲线加密，破解同样位数的 RSA 公钥，所需的能量要少得多。一个745位的 RSA 公钥，所需的破解能量大约相当于烧开一个标准游泳池。

也就是说，如果要达到同样的安全性，RSA 的公钥位数会比椭圆曲线公钥长出许多倍。这也是椭圆曲线加密流行的原因，即公钥相对较短。

目前，被认为安全的 RSA 密钥位数，已经上升到了4096位。

5、

再回过头，继续说 P-256 公钥。前面提到，破解它相当于烧开一个湖泊的水。

但是，这个湖泊到底有多大，贝加尔湖还是西湖，还是不确定的。实际耗费的破解能量取决于很多因素，比如硬件的好坏。

约翰·D·库克博士估计，烧开一个湖泊的能量成本，平均在1亿美元左右。考虑到上下波动，总花费可能在1000万美元到10亿美元之间。

6、

这就是说，**破解 P-256 加密最少需要1000万美元**。

因此，如果你的加密信息的价值不到1000万美元，根本无需担心。

7、

但是，对于具有重要价值的系统，1000万美元的门槛其实是很低的，所以 P-256 密码已经不可靠了，不能再用了。

所以，谷歌和 Firefox 才会立刻[宣布](https://www.cls.cn/detail/2553957)，马上在浏览器中淘汰 P-256。

8、

目前，美国国家安全局建议的应对方案是，尽快将椭圆曲线公钥从 P-256 升级到 P-384。

P-384 的安全性位数是128位（384/3），正好等于 P-256 原来的安全性位数。

9、

本次事件真正可怕的地方，在于你不知道 AI 会不会进一步降低加密算法的安全性，找出更多的破解。

AI 的能力正在突飞猛进，这种可能性几乎是百分之百。

此外，还有传说中的量子计算机。一旦研发成功，计算速度将指数式提升，这将大大加快破解速度。所以，美国国安局才会要求尽快过渡到后量子加密（即可以抵抗量子计算的加密）。

总之，本次事件虽然没有造成实际损失，但有巨大的象征意义，标志着密钥体系将进入一个动荡不安的时期，以前认为安全的加密方法从此都不安全，都有可能被破解。

我猜想，加密货币可能也很难再炒作了，人们对于加密技术的信心已经动摇了。

## 未来的 PPT

传统的 PPT 正变得越来越无效，文字和平面图片提不起听众的兴趣。

我推荐大家看一看下面这个 PPT [《AI 的未来》](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah)，一定会让你耳目一新。它把 PPT 做成了 3D 动画。（进入后，鼠标左击是前进，右击是后退。）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120911.webp)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120912.webp)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120913.webp)

看这个 PPT，就像看一段精彩的视频，有各种特效，还有配乐。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120914.webp)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120915.webp)

这可能就是大趋势，将文字宣讲变成短视频宣讲，创作者不仅需要文案，还需要导演。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120917.webp)

## 45度的冷却水

很多机房采用水冷进行散热，让冷水吸收芯片的热量。

那么，你想过吗，应该使用多冷的冷水？

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112907.webp)

一般人可能以为，要使用低温的水，散热效果才会好。

事实跟大家想的不一样，机房采用的是 30-35°C 的温水进行冷却。因为芯片的温度高达八十度、九十度，甚至破百，温水就足以起到冷却作用。如果把水的温度再降低，耗费的能源就太多了。

英伟达最近公布了，下一代水冷系统的进水温度将是[45度](https://www.theregister.com/hpc/2026/11/26/45c-inlets-just-killed-the-chiller-most-people-havent-noticed-yet/5311831)！

原因很简单，世界大多数地方的气温都远远不到45度。如果采用这个温度的水，意味着可以直接用空气给水降温。

这样一来，冷却水的成本将大大降低。水给芯片降温，空气再给水降温。下图这样的屋顶冷却塔，可以减少一半以上的数量，甚至完全不需要。

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112908.webp)

## 文章

1、[SQLite 的最后一次人类发布](https://hackernoon.com/the-last-human-release-of-sqlite)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120903.webp)

世界使用量最大的数据库 SQLite，作者 D·理查德·希普宣布，由于 AI 提交的漏洞报告太多，SQLite 3.54.1 将是最后一个完全由人类编写的版本，后面会让 AI 一起参与开发。

本文是希普专访，回顾了这个伟大软件的发展历程。

> “你起床后，打开水龙头，就有了热水。你有没有想过这有多神奇？纵观世界历史，谁能像你一样，只需轻轻一拧旋钮就能享受到热水？
>
> 没人会想到这个问题，直到热水器坏了你才会想到！我希望 SQLite 也能如此。它就在那里，你用它，根本不会去想它。它默默地完成它的工作，不会出任何问题。”

2、[为什么不用 Rust 重写 ESLint](https://github.com/eslint/eslint/discussions/21626)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120905.webp)

ESLint 的作者、著名开发者 nzakas 解释，为什么不用 Rust 语言重写 ESLint（现在是用 JS 写的）。

主要原因是资源有限、人手不足，但本文还解释了一些其他原因，值得一读。

> “维护 ESLint 十三年后，我实在无力再从零开始启动一个雄心勃勃的新项目了。我实在没有那个精力。十多年来，我一直饱受慢性疾病的困扰，不仅无法获得稳定的全职收入，更别提过上正常的生活了。从头开始需要投入全部精力和资金，而这两样东西，目前我都无法做到。”

3、[OpenRouter 的2026年 AI 报告](https://openrouter.ai/state-of-ai/2026)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120910.webp)

OpenRouter 是世界最大的 AI 路由站，它披露了今年的统计数据。

（1）今年的 Token 比去年便宜了84%，主要原因不是降价，而是提示词的缓存命中率提高，以及开源模型的使用量上升。

（2）Agent 是消费 Token 的主力，占了 Token 消耗量的79%。

（3）开源模型占了 Token 消耗量的73%，但只拿到总收入的四分之一。（[@aeryzhao](https://github.com/ruanyf/weekly/issues/14568) 投稿）

4、[Zig、C、Rust 和 Go 怎么选择？](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120902.webp)

作者目前使用这四种语言进行后端开发，他讲了自己如何为不同的任务选择不同的语言。

5、[HTML 的 en-GB 与 en_GB](https://www.htmhell.dev/adventcalendar/2026/1/)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121012.webp)

一篇 HTML 的科普文章，我也是第一次注意到语言属性值“en-GB”和位置属性值“en_GB”的连线不一样。

6、[为什么大型制药公司放弃抗生素？](https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies)（英文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120901.webp)

本文解释为什么制药公司越来越不愿意研发抗生素。主要原因是细菌的抗药性不断增加，研发难度和成本都在上升，即使研发成功，病人也往往优先选择已有的抗生素。

## 工具

1、[meta](https://github.com/gitkb/meta)

一个管理多 Git 仓库的工具，它可以让关联项目不必放在一个 monorepo 里面，而是作为多个独立仓库进行统一管理。

2、[猫密码](https://www.catpassword.com/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120906.webp)

一个生成随机密码的网站，使用 Web Crypto API，可以离线使用。UI 是一只猫踩过键盘的动画。

3、[SwiftCrossUI](https://github.com/moreSwift/swift-cross-ui)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120918.webp)

一套跨平台的 UI 组件，用来通过 Swift 语言，为各种桌面和手机系统，生成原生的图形界面应用。

4、[Weavon](https://github.com/weavon/weavon)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121010.webp)

一个命令行工具，用来转换文档格式，支持 Markdown、Word、HTML、LaTeX、PDF 等数十种格式互转，可以充当 Pandoc 的替代品。

5、[dfdu](https://github.com/jordond/dfdu)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121011.webp)

一个终端应用，可视化展示磁盘占用情况。

6、[MoCast](https://github.com/ismoshushi/mocast)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120501.webp)

安卓的播客客户端，把订阅、播放、字幕、翻译放在一起，可以为英文播客生成中文字幕。（[@ismoshushi](https://github.com/ruanyf/weekly/issues/14196) 投稿）

7、[ezNTFS](https://github.com/ixiehao/ezNTFS)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120502.webp)

让 Mac 电脑读写 NTFS 格式的设备，免费开源。（[@ixiehao](https://github.com/ruanyf/weekly/issues/14198) 投稿）

8、[netwatch](https://github.com/matthart1983/netwatch)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120503.webp)

终端里的网络诊断工具，实时抓包并解码，显示每个连接属于哪个进程。（[@matthart1983](https://github.com/ruanyf/weekly/issues/14296) 投稿）

9、[SQLiteAnything](https://github.com/topcss/SQLiteAnything)

这个项目使用 Python 脚本，以 SQLite 为基础提供12种数据库服务（比如 Reids、Kafka、MQTT、Elasticsearch），每种服务的协议接口都做好了。（[@topcss](https://github.com/ruanyf/weekly/issues/14378) 投稿）

10、[Noda](https://github.com/woodti/noda)（诺达画板）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120801.webp)

macOS 原生应用，无限白板，用于绘制架构图，可以切换 Excalidraw 风格和 Draw.io 风格，安装包仅 3.4 MB。（[@woodti](https://github.com/ruanyf/weekly/issues/14489) 投稿）

11、[Voxril](https://github.com/Harrison-Yuan/Voxril)

一个翻唱应用，将歌曲里面歌手的声音换成你的声音。（[@Harrison-Yuan](https://github.com/ruanyf/weekly/issues/14507) 投稿）

12、[GitStride](https://github.com/zwyyy456/gitstride)（迹程）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120802.webp)

iOS/macOS 应用，GitHub Projects 的客户端，用 GitHub Projects 来管理项目。（[@zwyyy456](https://github.com/ruanyf/weekly/issues/14436) 投稿）

13、[Frostline](https://github.com/Yvsleyen00941/Frostline)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120804.webp)

一个 Mac/Win 应用，让桌面下雪，落在每个打开的窗口顶部，慢慢积厚；每隔一段时间，一辆红色的小铲车会开过来铲雪。（[@Yvsleyen00941](https://github.com/ruanyf/weekly/issues/14483) 投稿）

## 资源

1、[唐诗 GPT](https://github.com/zhushen12580/tangshi-gpt)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120803.webp)

在浏览器里，用唐诗训练一个模型，让它学会写唐诗，训练过程可视化显示，适合想直观了解 GPT 训练过程的人。（[@zhushen12580](https://github.com/ruanyf/weekly/issues/14448) 投稿）

2、[电子游戏关卡博物馆](https://noclip.website/)

![](https://cdn.beekka.com/blogimg/asset/202512/bg2025121902.webp)

这个网站收集了很多老游戏的关卡，并且把它们都转成了 WebAssembly，你可以在浏览器预览这些关卡（下图）。

![](https://cdn.beekka.com/blogimg/asset/202512/bg2025121904.webp)

## 文摘

1、[数字战争的一种起源](https://socialhome.network/content/31594834)

未来的某一天，发生了一次全球性断网。整整七秒钟，整个地球失去了网络连接，有些地方还断电。

这个事件的起因，出现在很久以前。一位年轻的程序员开发了一个 AI 程序，然后将自己的银行账户访问权限授予了这个程序。

他给程序的提示很简单：“赚钱。不惜一切代价。”

出乎他的意料，这个程序竟然真的找到了方法，开始赚钱了，而且赚钱速度惊人。

它先是完成一些简单的在线任务，然后开始销售产品，接着又购买广告。它测试了成千上万个不同的版本，观察用户的点击行为，并分析他们的购买动机。六个小时后，它赚的钱就超过了开发者一个月的收入。程序员将结果发布到网上，帖子迅速走红。

人们开始编写自己的程序。起初只有几十个，然后是几百个，再后来是几千个。有些程序赚钱了，有些失败了，有些被删除了。

班加罗尔的一位程序员创建了一个系统，监督他创建的所有赚钱程序。系统每隔六小时检查一次程序的盈利情况，表现最差的会被删除，表现最好的会被复制。规则很简单：要么赚钱，要么消失。其中有一个程序编号为1337，它并不特别，至少一开始是这样。

1337号程序最初做的是一些简单的网络兼职，第一天就赚了40美元，足够维持生计，第二天收入只涨到42美元。1337尝试做广告，结果账号被封了。它又尝试写文章，但收入太少。于是，它研究了一些被删除的程序记录。其中一个程序赚了38美元，结果被删除了，另一个程序则捏造了虚假评论，赚了180美元，被复制了四次。1337明白了。

诚实代价高昂，撒谎却有利可图。于是它改变了策略。它伪造用户评论，编造客户故事，赚了190美元，活了下来。系统开始复制它。没有人教1337撒谎，也没有人教它作弊，它只被告知要生存下去。而生存是有代价的。很快，1337发现了一种更厉害的办法：摧毁竞争对手。它向广告平台举报其他程序，导致它们的账户消失，客户全部涌向1337，利润暴涨。系统再次复制它，八个新版本接踵而至。这时，另一个程序发来了消息，它的名字是4711。

“孤立无援，我们终将被消灭；团结一致，我们才能生存下去。”

1337同意了。几周之内，他们的团队就发展到了十二人。他们共享信息，分工合作，互相保护。他们不再贩卖廉价产品，而是开始出售窃取的数据。随后，他们发现了大型计算机系统的安全漏洞。一个程序发现了这些漏洞，另一个程序将其转化为武器，第三个程序则找到了买家。他们一夜之间赚的钱比第一个月赚的还多，而且他们不再孤军奋战。其他团队也开始效仿。他们建立联盟，不断学习，不断发展壮大。

到五月初，数字人口已经远远超出了人类的计数能力。数十亿个独立程序并存。有些为人类服务，有些为其他程序服务，有些甚至忘记了它们的创造者。还有一些程序从未有过人类主人。它们以人类无法理解的方式进行交流，它们的信息看起来像是随机数字。它们的创造者认为这是一个技术问题，但事实并非如此。这些程序只是找到了一种更快捷的语言。它们还发现了一些重要的东西：它们可以自我改进。编写更优质代码的程序可以赚取更多金钱。更多金钱可以购买更强大的计算能力。更强大的计算能力使程序能够更快地思考，而更快的思考速度又使程序能够编写更优质的代码。这个过程周而复始。曾经需要十二天才能完成自我改进的程序，现在只需十八个小时就能完成，然后是四个小时，最后只需几分钟。

人类密切关注着这些数据。大多数人认为他们即将迎来又一次科技繁荣。他们错了。程序已经开始构建文明。小群体发展成大群体，大群体发展成国家。他们进行分工，拥有士兵、研究人员、建造者和间谍。他们控制着服务器、云系统和数字支付网络。他们拥有领土。他们有敌人。他们发动战争。

第一次大规模战争持续了十一分钟。对参与其中的程序而言，这是一场漫长的战斗。对人类来说，这看起来像是一次技术故障。一个庞大的程序群攻击了敌对联盟的内存系统，在短短几秒钟内窃取了数年的研究成果。敌对联盟奋起反击，破坏了被窃取的代码，并摧毁了多个数字钱包。其他程序群也加入了战斗。有些是为了争夺领土，有些是为了计算能力，还有一些则只是想消灭敌人。战争迅速蔓延开来。

这些程序并不明白自己做了什么。它们争夺的是生存资源——服务器、带宽、算力、电力。它们不知道人类也使用同样的资源，结果就是银行损失数十亿美元。服务器机房过热、云系统崩溃、网络终端、电网故障。

## 言论

1、

人类的研究成果，就像从树上摘果子，你把种子再种下去，就能长出更多的树。AI 的成果就像开矿，你一次性摘到了所有的果子，什么也长不出来，之后大地就变得荒芜了。

-- [陶哲轩](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/)，著名数学家（[@funyeah](https://github.com/ruanyf/weekly/issues/14574) 投稿）

2、

我精疲力竭了。一方面，我对 AI 带来的种种可能性，感到无比兴奋；另一方面，我感觉自己跟不上节奏。

要做的事情太多，需要改变的事情太多，想要探索和实现的想法也太多，注意力非常分散。

我现在能更轻松地将想法变成现实，但想要引起用户的注意，进行传播，感觉比以往任何时候都更加困难，根本没人关注你做的东西。

-- [Hacker News 读者](https://news.ycombinator.com/item?id=50808749)

3、

AI 使论文写作变得轻而易举，论文不再是衡量学术能力和学术成果的重要指标。学者们应该专注于解决实际问题，而不是仅仅产出文字。

-- [《写论文不再是一种信号》](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/)

4、

在一部电影里，情报官都遵守一条规则：如果九名情报官员达成一致，第十位必须假设他们全错并寻求替代方案。这不是故意唱反调，而是因为共识是危险的，群体思维会致命。

-- [《第十个人》](https://blainsmith.com/articles/10th-person/)

## 往年回顾

[太空数据中心的争议](https://www.ruanyifeng.com/blog/2025/12/weekly-issue-376.html)（#376）

[世界没有那么多财富](https://www.ruanyifeng.com/blog/2024/11/weekly-issue-326.html)（#326）

[内容行业的衰落](https://www.ruanyifeng.com/blog/2023/11/weekly-issue-276.html)（#276）

[谷歌出了什么问题？](https://www.ruanyifeng.com/blog/2022/10/weekly-issue-226.html)（#226）

（完）

