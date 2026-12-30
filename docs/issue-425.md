# 科技爱好者周刊（第 425 期）：数学末日

这里记录每周值得分享的科技内容，周五发布。

本杂志[开源](https://github.com/ruanyf/weekly)，欢迎[投稿](https://github.com/ruanyf/weekly/issues)。另有[《谁在招人》](https://github.com/ruanyf/weekly/issues/14058)服务，发布程序员招聘信息。合作请[邮件联系](mailto:yifeng.ruan@gmail.com)（yifeng.ruan@gmail.com）。

## 封面图

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122406.webp)

成都新建成的一个社区公园，取名为“墙墙猫公园”，原因是以前这块空地上，经常有小朋友玩躲猫猫游戏。（[via](https://www.gooood.cn/hide-and-seek-park-by-atelier-scale.htm)）

## 数学末日

上周，网上出现了一个叫做“[数学末日](https://defensesindepth.bio/mathocalypse-tracker/)”的网站。

它很简单，页面展示了一个 10 x 10 的方格图。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122402.webp)

这些方格代表了2026年年初人类没有解决的最难的100道数学难题。现在是年底，一年过去了，多少道题已经解决了？

网页上写得很清楚，**46道**！

你能相信吗，2026年一年人类未解的数学难题少了近50%。

这些都是历史上最难的数学题，否则不会留到现在。如果能够解决它们，那么其他题目就更不在话下了。

原因自然就是 AI。在图中，咖啡色方块代表是 AI 证明的，蓝色方块是 AI + 人共同证明的，咖啡色 + 蓝色方块代表有多篇证明论文，既有 AI 提交的，又有 AI + 人共同署名提交的。黑色方块代表是人类证明的，剩下的浅色方块代表还未解决。

仔细看，图里只有一个黑色方块！

46道已经解决的数学难题，只有一道是人类证明的，剩下的45道都是依靠 AI 证明的。

排名前10的数学难题，更是已经解决了7道。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122403.webp)

第一的黎曼猜想，AI 给出了证明；第二的指数时间假设（Exponential-Time Hypothesis），则被 AI 证伪了。目前，未解决的最难题目是排在第三的“P vs NP”，尽管有模型声称连它也被证明了。

2027年的 AI 肯定比2026年更强大，我们完全可以合理假设，剩下还未解决的54道题明年也会得到证明。

那么，**一旦所有数学难题都被证明了，数学会怎样，人类会怎样？** 这种科幻小说都不敢写的情景，突然在2026年底变成了迫在眉睫的现实问题。

有人把所有数学难题都被证明的那一天，称为“数学末日”。这个词的英语是 Mathocalypse，由数学（math）+ 末日（apocalypse）两个单词合成。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122404.webp)

为什么没有了数学难题可证明，就是数学末日？原因很简单，目前数学界的运作方式就是靠解题在推动。

数学家被认可、被授奖、拥有学术地位，全看他/她解决了什么题目。菲尔兹奖的颁发标准、张益唐从流浪到被聘为教授，都在于证明了数学难题。

一旦没有数学难题可证明，拿什么去评奖，去识别人才？怎么激励年轻人投身数学？没有了年轻人才，人们又失去了对数学的好奇心和追求，这算不算“数学末日”？

这种事情其实发生过，我想到了一个例子。10年前的2016年，AlphaGo 击败了围棋世界冠军李世石，证明了围棋可以用算法解决，人类在围棋上不可能战胜计算机。

十年过去了，围棋发展得好吗？我不是围棋界人士，不敢断言。

我的感觉是，围棋的热度明显降了，好像也没人把追求棋艺当作终生事业了。如今的围棋更多回归于一种智力游戏了。

数学会不会步围棋的后尘？

现在看上去，AI 解决所有的数学猜想，只是时间早晚。但是，AI 解决了，不等于人类理解了，人类的好奇心是不会消失的。我想数学还是会继续发展，但以解决难题来衡量价值的学术模式应该是维持不下去了。

## 语义化版本已死

这些年，最流行的软件版本管理方法，就是语义化版本（SemVer）。

每个版本有大版本、小版本、补丁号三个号码，比如 v4.2.1。用户根据自己的需求，选择安装哪个版本。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122408.webp)

需要打补丁，就升级补丁号版本；增加功能，就升级小版本；进化到下一个架构，就升级大版本。

但是，这在 AI 时代还适用吗？最近有一篇文章，就认为[语义化版本已死](https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html)。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122405.webp)

他的理由是，之所以采用语义化版本，是因为代码升级和维护的成本太高，需要控制每次升级的工作量和风险。

但是，AI 不存在这个问题，代码升级和维护的成本低得多，那么为什么不每次都升级到最新版本？老版本延迟升级越久，安全风险就越大。

所以，把代码交给 AI 以后，只有一种升级策略：就是始终升级到最新版本。

因此，他预言语义化版本已死，将来流行的版本管理方法将是日期版本，通过发布日期来标记版本，比如 v2026.12.31。这样既方便人类记忆，也简化管理。

## MIT + NO CLAUDE 许可证

网上出现了一种 [MIT + NO CLAUDE](https://github.com/the-shop/mitnc) 许可证。

凡是带这个许可证的代码，任何人都可以自由使用，只有 Anthropic 公司不得使用。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122407.webp)

它在 GitHub 上已经得到2万多颗星，据说1万多个项目已经采用了该许可证。

我建议中国开发者的开源代码可以使用这个许可证。

Anthropic 公司严格禁止中国人使用他们的产品，那么也应该禁止该公司使用中国人的智力成果。

虽然可能没什么用，但至少表明了我们的态度，抗议 Anthropic 公司的歧视性做法。

## 一句话新闻

1、[宜家马拉松](https://www.washingtonpost.com/lifestyle/2026/12/16/longest-possible-trip-through-ikea-was-an-actual-marathon-store/)

宜家商场很大，大到可以举办马拉松。

一家英国的宜家商场，成功举办了一次商场内的马拉松，把迷宫般的过道串连起来，在家具间进行赛跑。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122201.webp)

一共要跑34圈，才能完成42.195公里的马拉松。这也告诉我们，完整逛一次宜家，商场内步行距离会超过1公里。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122202.webp)

比赛在商场关门后的晚上7点15分进行，次日凌晨1点15分结束，这样不影响第二天营业。冠军成绩是3小时17分40秒。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122203.webp)

2、[Token 自由岛](https://finance.sina.com.cn/roll/2026-12-23/doc-inkfcifh0834099.shtml)

浙江黄龙岛联合阿里，宣布成为“Token 自由岛”。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122401.webp)

游客登岛可领千问办公一年会员，长期旅居创业者可领千问办公10亿 Token。

虽然这比较像广告，而且实际上恐怕很少人会单单因为 Token 而上岛，但是传播效果很好，10亿这个数字听起来很多。以后也许会有很多效仿，我已经能想象，超市的海报“买一个鸡蛋送10万 Token”。

3、[手工开发者的悲剧](https://x.com/IndieGameJoe/status/2134655237818294442)

一个英国游戏开发者，花了五年时间，开发了一款独立赛车游戏。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122410.webp)

游戏上市后，有人使用 AI，只用20分钟就做出了游戏的克隆版，放上了 GitHub，供人免费下载，还嘲笑原作者为何要花5年时间。

那位英国开发者又气又伤心，宣布从此退出游戏开发。

这就是 AI 时代，根本无从逃避。即使你坚持不用 AI，别人也能用 AI 复制出克隆品，轻松击败你。

4、[蓝牙7.0协议](https://www.makeuseof.com/the-next-version-of-bluetooth-will-stream-video/)

蓝牙协议最近通过了7.0版本，将低功率状态下的传输速率，一下子从 2Mbps 提升到 7.5 Mbps。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122412.webp)

这个速率已经可以实时播放 720p 的视频了。如果压缩率大一点，甚至可以播放 1080p 的视频。

这意味着，设备之间的近距离流媒体传输，不再需要 Wifi。任何带摄像头的设备（智能眼镜、智能手表、汽车后视镜……），都可以通过蓝牙把实时画面传给手机。

这太方便了，大大扩展了使用场景，肯定会出现很多全新的玩法。

## 工具

1、[Stalwart](https://github.com/stalwartlabs/mail-server)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122413.webp)

开源的一体化全功能邮件服务器，可以将服务器用来收发邮件。

2、[binvis.io](https://binvis.io)

![](https://cdn.beekka.com/blogimg/asset/202608/bg2026082901.webp)

上传任意二进制文件，显示该文件的字节可视化图。

3、[Kahuna](https://github.com/hummingme/kahuna)

![](https://cdn.beekka.com/blogimg/asset/202504/bg2025040901.webp)

浏览器插件，用来管理浏览器内置 indexedDB 数据库，如果当前网页使用了 indexedDB，也会自动提示。

4、[Dropflow](https://github.com/chearon/dropflow)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122414.webp)

一个独立实现的 CSS 引擎，不通过浏览器就能渲染 CSS 代码，适合用于后端渲染网页代码生成 PDF 或图像。

5、[BunkerWeb](https://github.com/bunkerity/bunkerweb)

![](https://cdn.beekka.com/blogimg/asset/202412/bg2024123106.webp)

开源的 Web 应用防火墙（WAF），过滤网站的恶意请求。

6、[Corvus](https://github.com/corvus-gateway/corvus)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122310.webp)

一款开源的反向代理，内置了 Web 应用防火墙（WAF）、免费 SSL 证书及自动续期、请求限速、机器人防护等。（[@moonjikwang](https://github.com/ruanyf/weekly/issues/15404) 投稿）

7、[Airtrove](https://github.com/bonaysoft/airtrove)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122302.webp)

运行在 Cloudflare Workers 的媒体服务器，支持找片、下载、播放等各种功能，不需要自己架设 NAS。（[@saltbo](https://github.com/ruanyf/weekly/issues/15287) 投稿）

8、[GeoSketch](https://github.com/Allen-Lofy/GeoSketch)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122326.webp)

一个开源的桌面软件，用作几何画板，绘制数学曲线。（[@Allen-Lofy](https://github.com/ruanyf/weekly/issues/15449) 投稿）

9、[svg2lottie](https://github.com/XueHua-s/svg2lottie)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122327.webp)

基于 Rust + WebAssembly 的网页应用，将 SVG 与 CSS 动画编译为 Lottie JSON 格式。（[@XueHua-s](https://github.com/ruanyf/weekly/issues/15490) 投稿）

10、[zerorgb](https://github.com/sao-coding/zerorgb)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122328.webp)

Windows 开源应用，控制 RGB 灯效、风扇曲线等硬件。（[@sao-coding](https://github.com/ruanyf/weekly/issues/15563) 投稿）

11、[TapMap](https://github.com/olalie/tapmap)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122329.webp)

跨平台的桌面软件，可视化显示当前电脑与什么位置进行网络通信。（[@olalie](https://github.com/ruanyf/weekly/issues/15634) 投稿）

## 资源

1、[看会儿画](https://art.halfbvg.com)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122303.webp)

在线画廊，收录了2.4万幅世界各国的名画，可以放大查看高清图片。（[@AnonBug](https://github.com/ruanyf/weekly/issues/15289) 投稿）

2、[Sidonia](https://github.com/Aleph1-9012/Sidonia)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122325.webp)

Linux 开机启动软件 GRUB 的一套黑、红、白配色的主题，共5种。（[@Aleph1-9012](https://github.com/ruanyf/weekly/issues/15410) 投稿）

3、[PostgreSQL 实例教程](https://github.com/boringcollege/postgres-by-example)（Postgres by Example）

一个通过 SQL 示例学习 PostgreSQL 数据库的教程，每节课都很简短，只需几分钟即可读完，并且都配有一个 .sql 文件。

4、[Docker 轻松上手](https://learn-how-docker-works.vercel.app/)

![](https://cdn.beekka.com/blogimg/asset/202601/bg2026011401.webp)

一个开源的互动式 Docker 入门网页教程（Docker made easy）。

## 图片

1、[2026年新建筑](https://www.timeout.com/travel/best-things-to-do-in-the-world-2027)

国外网站 Timeout.com 评出了2026年的几个很酷的建筑。

（1）挪威鲸鱼博物馆

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122204.webp)

这个博物馆有一个弧形屋顶，形似鲸鱼的背，游客可以漫步其上，饱览挪威海的壮丽景色。

（2）瑞典水晶桑拿房

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122205.webp)

这个建筑位于瑞典的一个雕塑公园，远看像一个巨型紫水晶，你绝对想不到，里面是供人排汗放松的桑拿房。

（3）哥本哈根水乐园

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122206.webp)

丹麦哥本哈根的一座海滨水乐园，在两栋楼之间设置了一个室外游泳池。

（4）上海大歌剧院

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122207.webp)

黄浦江畔的上海大歌剧院有一个屋顶露台，行人可以从室外的螺旋楼梯，直接走上露台。

2、[芯片毯子](https://www.righto.com/2026/12/navajo-chip-weaving-lm100.html)

一个美国编织艺术家，专门编制芯片图案的毛毯。

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122208.webp)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122209.webp)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122210.webp)

如果不说，还真看不出来，她编织的是芯片。

## 文摘

1、[电影的假雪花](https://www.popsci.com/environment/fake-snow-movies-its-a-wonderful-life/)

电影发明之后，人们想了很多办法，在电影里面用假雪花模拟下雪。

最早的时候，20世纪初，假雪花就是棉花。棉花被拉成细小蓬松的绒毛，从屋顶垂落，在空中轻轻飘动，看起来几乎和真的雪一模一样。

问题是，这样的棉花极易燃，在炽热的舞台灯光下尤其危险。因此，棉花必须经过防火处理才能使用，但还是存在严重的火灾隐患。

后来，20世纪30年代和40年代初，雪的替代品是漂白或涂白漆的玉米片。它可以模仿飘落的大雪花的宽阔形状，还可以将它们与粉末混合，使其看起来像雪堆。

但是，玉米片又大又硬，掉下来的时候看起来很假。更大的问题是它们声音很大，落地时发出“噼啪”声，演员踩上去也会发出噼啪声，使得拍摄现场对话几乎不可能。

电影公司也曾尝试用刨碎的石膏、盐、混凝土粉尘、切碎的鸡毛来代替真雪。不过，这些东西对土壤和植物有害。

最令人瞠目结舌的替代品是石棉。这种天然矿物防火、价格低廉，而且轻盈无比。它卷曲的白色纤维在镜头前看起来也十分逼真，酷似雪。但是，那时的人还不知道，石棉是很强的致癌物。

1946年，著名电影《It‘s a wonderful life》创造了一种全新的雪花替代品。摄制组用肥皂片、糖、水、泡沫灭火剂混合，做出了一种泡沫状白色混合物。它可以粘附在衣服上，保持形状，甚至踩在上面会留下脚印，而且不会嘎吱作响。这意味着在拍摄的同时，可以录制实时对话。

整个下雪装置由加压罐和隔音风机组成。这些机器吊装到脚手架上，泡沫溶液输送上去，然后风机把泡沫吹出来，从空中落下就像真的下雪。这种新型人造雪，可以模拟坚硬的雪，也可以模拟柔软的雪，软硬程度由泡沫的添加剂决定。

这种造雪方法非常受欢迎，一直沿用到20世纪80年代。那时，人们开始用可生物降解的碎纸或者液体肥皂，来制造假雪花。

## 言论

1、

很多人说，以前的互联网更好。其实，他们怀念的并非那时的互联网，而是青少年时期那种初次体验一切的经历：结识新朋友或恋人，接触新思想和亚文化等等。

-- [《互联网并没有变差，只是你老了》](https://www.seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/)

2、

人类是追求舒适的生物，我们总是选择阻力最小的道路，不这样做非常困难。但是，这样不利于一个人的成长，成长需要逆流而上，你需要刻意地为自己引入阻力。

-- [《阻力是成长的必要条件》](https://jameelur.com/blog/overcoming-friction-leads-to-growth)

3、

我不知道接下来会发生什么。但我觉得不会无聊。

-- [Daniel Stenberg](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/)，curl 项目创始人，展望2027年 AI 对项目的影响

4、

我遇到一个网站的验证码，点击后弹出一个窗口，提示有2个“手动验证步骤”：1. 按 Win + R 键；2. 按 Ctrl + V 键，然后按“运行”按钮。

起初我以为这是一种新型的验证码，需要操作实体键盘。但我很快意识到，这是诱骗我在自己的电脑上，运行复制到粘贴板的脚本。

-- [Hacker News 读者](https://news.ycombinator.com/item?id=49084404)

5、

追逐每个潮流并不会让你成为更优秀的工程师，也不会让你成为更好的人，但它绝对会让你更容易分心。

有些人每周都追逐新的模型，就属于这种情况。

-- [《错过的乐趣》](https://luminousmen.com/post/the-joy-of-missing-out/)

## 往年回顾

[预测是新的互联网热点](https://www.ruanyifeng.com/blog/2025/12/weekly-issue-378.html)（#378）

[AI 模型不是一门好生意](https://www.ruanyifeng.com/blog/2024/12/weekly-issue-328.html)（#328）

[棘手的 AI 版权](https://www.ruanyifeng.com/blog/2023/11/weekly-issue-278.html)（#278）

[人类和人生的意义](https://www.ruanyifeng.com/blog/2022/10/weekly-issue-228.html)（#228）

（完）

