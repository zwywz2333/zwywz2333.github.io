# 张文砚作品集网站

使用新版 58 页作品集 PDF 的讲述顺序和拆分素材制作的静态网站。封面的月球、猫群、轨道标记与文字分层呈现；素材载入完成后点击“进入档案”，转场至项目目录。网站保留开化寻踪，并新增浙江医保 AI 短片，因此网站目录有五个项目；新版 PDF 本身仍是四个项目。

## 本地预览

在本目录运行：

```powershell
python tools/serve.py --port 4175
```

访问 <http://127.0.0.1:4175/>。封面进度条用约 1.5 秒完成动画，素材在后台继续预载；其后三颗四芒星依次对应读取、权限验证和进入。加载文字与百分数位于画面中心，进度线横贯视口；验证后文字与百分数柔和左移，右侧进入按钮接续显现，三颗星始终保持页面居中。目录顺序为 Pacer、浙江医保 AI 短片、开化寻踪、Shower Enjoyment、Personal Practice。前两项使用新版独立档案卡素材，开化项目保留旧卡片；桌面五列排列，手机端两列排列。每张卡片后的月球在悬浮或键盘聚焦时滑出，离开后收回。目录品牌下方的“返回入口”通往加载页。

## 内容对应

| 页面 | 原 PDF 页码 |
| --- | --- |
| 封面 `index.html` | 1 |
| 关于 `profile.html` | 2、58 |
| 联系 `contact.html` | 微信二维码 |
| 目录 `home.html` | 3 |
| Pacer 产品设计实习 | 4–27 |
| 浙江医保 AI 宣传短片 | 28–34 |
| 开化寻踪（站点保留） | 旧版 PDF 22–36 |
| Shower Enjoyment | 35–50 |
| Personal Practice | 51–57 |
| 致谢 | 58 |

项目页沿用新版 PDF 的构图与信息，章节和章内图片均采用临近吸附，使滚动保持自然停靠。桌面项目图幅为上一版的约 80%，仍保持居中；手机图幅维持满宽阅读。图片查看器按需读取原始 PNG 或 PDF 导出的高清备用图；方向键、点击按钮、触摸滑动均可翻页。单页章节不显示无效翻页按钮。章节入口提供进度和可选设计线索，阅读内容无需解锁。Pacer 按 Intervals、Google Play 展示页、Pacer UI Kit 三条工作线重新组织；浙江医保项目使用脚本、分镜、角色场景、AI 制作流程和系列成片的叙事结构。页面内嵌第 08 集「在他乡，看病也可直接结算」，播放器使用 `preload="none"`，访客主动播放时才读取视频。开化项目使用存档在 `assets/archive/kaihua` 的旧版项目原图，页码不会与新版 PDF 的图像映射冲突。

“关于我”页使用新拆分的高清图层，个人介绍与工作信息连贯排布；照片、文字、轨道随指针和滚动产生轻量分层视差，工作信息交错入场。手机端对工作与获奖信息另做可读文字排版。最新一页简历位于 `assets/resume.pdf`。介绍后和工作区均可进入独立微信二维码页；结尾采用原 PDF 第 60 页的 16:9 比例，并保留联系入口。

英文字体使用本机安装的 Clash Display Bold，中文大标题使用猴尊宋体，其余中文使用 HarmonyOS Sans SC。当前通过浏览器 `local()` 使用本机字体，发布时若希望所有访问者都看到相同字体，需要确认字体的网页分发许可，再将字体文件加入 `assets` 并改用 `@font-face url()`。

## 最新预览改动

About 页的联系方式、三段工作经历和获奖记录现为可选中、可缩放的网页文字，保留照片、标题与轨道素材。Work 区块在进入视口后依次显现；准星覆盖整页，指针停下后淡出。四个项目开场新增依据原作品集章节编写的“我的职责／设计决策／设计产出”导读。

## 维护

- `data/projects.json` 保存新版 PDF 页码、章节和项目说明；首页卡片按站点顺序显示五个项目。开化寻踪的旧版原图映射单独保存在项目数据的 `image_sources` 字段。
- `tools/build_site.py` 生成所有 HTML。修改页面结构后执行 `python tools/build_site.py`。
- `archive-v9.css` 负责全宽进度线、月球收放、紧凑的关于页、联系按钮和二维码页；`archive-v10.css` 负责浙江医保项目的视频播放器；`archive-v11.css` 负责五项目录布局；`archive-v8.css` 保留封面居中动效、关于页图层和柔和吸附；其余样式按版本逐层扩展。
- `archive.js` 负责载入、图片查看、章节导航和翻页。
- `assets/layers` 保存你拆出的封面、目录与关于页素材。封面光标使用 `crosshair-center.png` 与 CSS 轴线，保留完整的 `crosshair.png` 作为后续动效调整素材。
- `assets/full` 在本地保留 PDF 导出的备用图；`assets/portfolio-slides` 是上一版低分辨率预览留存，都不进入发布包。
- `assets/source-png` 按 PDF 页码存放新版 58 页作品集原图。第 1–3 页分别来自 `67.png`、`a02自我介绍.png`、`3146.png`；第 4–57 页来自 `001.png`–`054.png`；第 58 页沿用新版致谢页对应图。映射见 `data/source-images.json`。另保留目录页草稿 `directory-draft-a03.png`。
- `assets/videos/zhejiang-episode-08.mp4` 是医保系列第 08 集；该文件约 21.6 MiB，低于 GitHub 单个常规文件 50 MiB 的建议阈值。
- 截图目录当前包含 9 个最终 MP4，合计约 2.08 GiB，文件名从第 1 集跳到第 3 集；第 2 集需要补齐。其余成片不直接放入 GitHub Pages，以免超过发布站点 1 GB 的上限。
- `assets/wechat-qr-source.png` 是你提供的微信截图；网页只用 CSS 裁切二维码区域，不改动二维码像素。

`styles.css` 与 `script.js` 是旧版留存文件，不参与新版页面。不要直接修改生成的 HTML；重建会覆盖它们。

## GitHub Pages

公开地址：<https://zwywz2333.github.io/>。源代码仓库：<https://github.com/zwywz2333/zwywz2333.github.io>。

更新网站时，先运行 `python tools/build_site.py`，再运行 `python tools/package_site.py`。将发布包解压至仓库根目录，确保 `index.html` 位于根目录，然后提交并推送 `main` 分支。全部页面与素材使用相对路径，不需要后端路由。
