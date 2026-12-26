<div align="center">

# XXD Panel 366｜竖条纹大字·点彩积色·博物书封

**把照片主体化为竖向重复的冷色点彩大形，配暖色竖线、微小剪影与对称条纹大字。**

<strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 366 · 01 · 雪中白桦林"><br><sub>01 · 雪中白桦林</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 366 · 02 · 晨雾蓝山峦"><br><sub>02 · 晨雾蓝山峦</sub></td>
  </tr>
</table>

<p align="center"><sub>上半是原照片，下半是这个风格画出来的样子。</sub></p>

## 这是什么

原片里的暗影和深水，在下半张都洗成了亮蓝。底边散成细点化进纸面，再压上竖条纹大字。

**看点**

<table>
  <tr>
    <td valign="top" width="50%"><img src="./assets/examples/sample-05.png" alt="叠成一排还是那只狐狸"><br><sub>05 · 雪地红狐狸</sub><br><strong>叠成一排还是那只狐狸</strong><br>冰面上的赤狐正朝左转头，画里把它横向排成一列分身。两旁分身越往外越淡，把中间尖耳朵黑腿的正主托了出来，站着的狐狸像连拍一样有了动势。</td>
    <td valign="top" width="50%"><img src="./assets/examples/sample-04.png" alt="借天鹅嘴的橘色给浪分格"><br><sub>04 · 湖面白天鹅</sub><br><strong>借天鹅嘴的橘色给浪分格</strong><br>白天鹅那张，把嘴上那点橘色拉成几道竖线，穿进蓝浪里。横着的浪被橘线隔出了间距，孤零零的橘嘴也跟竖线、橘色的英文连上了。</td>
  </tr>
</table>

**偷学一招：** 新手常把插画框成方格子，底下另排文字。其实底边不用框线，靠点彩散进纸底就是图底消融。图和字共用底纸，版面自然就顺了。

这句能直接抄走：

> 暖白纸底装饰插画，冷色点彩平涂，借主体暖色拉竖线对比；下缘不设框线、散点化入纸底，下方排竖条纹大字。

**什么时候用它：** 偏暗的风景或动物照：雪地树林、远山、深色湖面上的水鸟。

**原名：** 竖列点彩<br>**关键词：** 竖向重复的大形阵列 · 硬边平涂与点彩积色 · 冷色主调与暖色竖线 · 微小剪影与无框消融下缘 · 中轴对称的竖纹大字与展签注

### 用之前知道

一个给 AI Agent（Claude Code、Codex 等）用的 Skill。你给它一张照片，它按 Panel 366 的原始提示词画出一张 PNG 成品。

- **能出哪些图：** 上下对照（上原图、下设计）、左右对照、只要设计图，或一套手机／平板／电脑／手表壁纸。可以多选，比例和像素随你定。
- **不是什么：** 不是滤镜，也不是套模板：每张都从你的照片重新画，一张照片一个独立任务。

## 三步用起来

**1. 安装。** Claude Code、Codex 等支持 Skills 的 Agent 都能用：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-366 --skill xxd-panel-366
```

装完重开一次 Agent 会话。也可以 `git clone` 本仓库，再把目录链接到 `~/.claude/skills/xxd-panel-366` 或 `~/.codex/skills/xxd-panel-366`。

**2. 确认 Agent 能生图。** 这个 Skill 不自带生图模型，用的是你 Agent 的生图能力，首选 GPT Image 2。

- Codex 开着内置生图时直接能用。
- Claude Code 等没有内置生图的 Agent，需要接一个 OpenAI 兼容的生图接口，五分钟配好，见[没有内置生图怎么配](#没有内置生图怎么配)。

不确定也可以直接用。不能生图时 Skill 会先停下来告诉你，不会白跑。

**3. 发照片，说一句话：**

> 用 xxd-panel-366 把这张照片做成 3:4 上下对照海报，配中文标题。

说清楚了就直接出图；没说到的（版式、比例、文字）它会问你，通常一两个问题。成品是 PNG，放在 `~/Desktop/xxd/xxd-panel-366/` 下本次任务的新文件夹里。

## 什么照片效果好

**效果好**

- 轮廓清楚、适合纵向重复排列的主体：一只猫、一只海鸥、一把伞、一束花
- 自带竖向线条或纵深结构的场景：白桦林、松林、窗帘、拱廊、床铺
- 光线洁净通透、主次分明的照片，便于抽出清亮的冷色主调与暖色点缀

**不太合适**

- 人物密集、物件杂乱堆满画面的照片，很难概括成利落的竖向重复大形
- 想要暗调厚重、浓郁夜景或写实光影质感的需求，画面会固定走向明亮高调的清冽底色
- 想要画上完整边框、非对称版式，或在注释里写抒情感悟的需求

## 样张

下面每张都是这个 Skill 用一张照片生成的成品。上下对照和左右对照用的是不同的照片。

### 上下对照：上原照片，下设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 366 · 01 · 雪中白桦林"><br><sub>01 · 雪中白桦林</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 366 · 02 · 晨雾蓝山峦"><br><sub>02 · 晨雾蓝山峦</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 366 · 03 · 冰湖枯芦苇"><br><sub>03 · 冰湖枯芦苇</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 366 · 04 · 湖面白天鹅"><br><sub>04 · 湖面白天鹅</sub></td>
  </tr>
</table>

<details>
<summary>再看 16 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 366 · 05 · 雪地红狐狸"><br><sub>05 · 雪地红狐狸</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 366 · 06 · 晴空飞海鸥"><br><sub>06 · 晴空飞海鸥</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 366 · 07 · 雪原独行客"><br><sub>07 · 雪原独行客</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 366 · 08 · 白纱后人影"><br><sub>08 · 白纱后人影</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 366 · 09 · 瓶中白郁金香"><br><sub>09 · 瓶中白郁金香</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 366 · 10 · 积雪青松枝"><br><sub>10 · 积雪青松枝</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 366 · 11 · 素瓶桉树枝"><br><sub>11 · 素瓶桉树枝</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 366 · 12 · 白底青苹果"><br><sub>12 · 白底青苹果</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 366 · 13 · 素布白盖碗"><br><sub>13 · 素布白盖碗</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 366 · 14 · 透亮玻璃壶"><br><sub>14 · 透亮玻璃壶</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 366 · 15 · 床面印花背心"><br><sub>15 · 床面印花背心</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 366 · 16 · 雪野红木屋"><br><sub>16 · 雪野红木屋</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 366 · 17 · 雾海长木桥"><br><sub>17 · 雾海长木桥</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 366 · 18 · 白墙拱形廊"><br><sub>18 · 白墙拱形廊</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 366 · 19 · 雾湖小木船"><br><sub>19 · 雾湖小木船</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 366 · 20 · 素墙蓝单车"><br><sub>20 · 素墙蓝单车</sub></td>
  </tr>
</table>

</details>

### 左右对照：左原照片，右设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 366 · 21 · 晨雾青竹林"><br><sub>21 · 晨雾青竹林</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 366 · 22 · 细雨玻璃窗"><br><sub>22 · 细雨玻璃窗</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 366 · 23 · 浅水立白鹭"><br><sub>23 · 浅水立白鹭</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 366 · 24 · 透明伞女子"><br><sub>24 · 透明伞女子</sub></td>
  </tr>
</table>

<details>
<summary>再看 14 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 366 · 25 · 灰大衣女子"><br><sub>25 · 灰大衣女子</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 366 · 26 · 白墙侧影人"><br><sub>26 · 白墙侧影人</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 366 · 27 · 白马蹄莲花"><br><sub>27 · 白马蹄莲花</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 366 · 28 · 素瓶干苇穗"><br><sub>28 · 素瓶干苇穗</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 366 · 29 · 白墙龟背叶"><br><sub>29 · 白墙龟背叶</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 366 · 30 · 白碟黄梨子"><br><sub>30 · 白碟黄梨子</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 366 · 31 · 鲜蓝莓白碗"><br><sub>31 · 鲜蓝莓白碗</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 366 · 32 · 褶皱白纸灯"><br><sub>32 · 褶皱白纸灯</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 366 · 33 · 白墙浅木椅"><br><sub>33 · 白墙浅木椅</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 366 · 34 · 海岸白灯塔"><br><sub>34 · 海岸白灯塔</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 366 · 35 · 白墙螺旋梯"><br><sub>35 · 白墙螺旋梯</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 366 · 36 · 雪地玻璃房"><br><sub>36 · 雪地玻璃房</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 366 · 37 · 雾海白帆船"><br><sub>37 · 雾海白帆船</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 366 · 38 · 雪空红缆车"><br><sub>38 · 雪空红缆车</sub></td>
  </tr>
</table>

</details>

## 常用说法

不用记参数，直接说就行：

| 你想要 | 直接这样说 |
|---|---|
| 上下对照 | 做成 3:4 上下对照 |
| 左右对照 | 做成 16:9 左右对照，左边放原图 |
| 只要设计图 | 只要设计，不要原图，9:16 竖版 |
| 一套壁纸 | 做一套手机、平板、电脑、手表壁纸，风格连起来 |
| 一次多种比例 | 同一张做 1:1、3:4、16:9 各一张 |
| 用自己的文字 | 标题就写「让风经过这里」，一个字都别改 |
| 不要文字 | 不要任何文字 |
| 指定文字语言 | 文字用日语 |
| 整个文件夹 | 把这个文件夹里的照片都做成上下对照 |
| 沿用上次 | 沿用上次的设置 |

习惯命令行也行，参数和上面一一对应：

```text
/xxd-panel-366 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale zh-CN
/xxd-panel-366 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-366 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

全部参数见[参数参考](#参数参考)。

## 常见问题

**一定要放原照片吗？** 不用。说「只要设计图」或者做壁纸，整张都是设计。

**文字是谁写的？** 默认由生图模型看着你的照片现写，你只定语言。要用自己的字就直说，会一字不改；也可以完全不要字。看起来像事实的信息（地名、日期、数字）只用你给的或照片里看得见的，不会编。

**不满意怎么办？** 说「再来一张」。它会从原照片重新画，而不是在上一张上修改，所以每次结果都不一样。

**批量会不会串？** 不会。每张照片单独生成，不借用别的照片的颜色、文字或构图。整批只问一次设置。

**我的照片会发到哪里？** 只发给你自己的 Agent 所用的生图模型。Skill 不往别处上传，也不在输出里显示接口地址和密钥。

**和其他 Panel 是什么关系？** XXD Panel 是一组风格，一个编号一种，互不影响，可以只装你喜欢的。想让 AI 按照片推荐风格，或者一次比较几个风格，用总目录 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)。

## 原始提示词

这个风格完全由小小东写的[原始提示词](references/original-prompt/zh-CN.md)决定。Skill 只在后面追加你选的版式、尺寸和文字设置，不总结、不翻译、不改写它。

阅读译文（只供阅读，不参与出图）：[English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 没有内置生图怎么配

需要一个支持 `gpt-image-2`（或兼容模型）的 OpenAI 兼容接口和它的 API Key。下面单独建一份配置，不影响你 Codex 本身的设置：

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 或你的兼容接口
env_key = "XXD_IMAGE_API_KEY"
EOF

# 写进 ~/.zshrc 或 ~/.bashrc，让 Agent 也能读到
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=你的密钥' >> ~/.zshrc
```

重开终端和 Agent 后，在本 Skill 目录里检查一次：

```bash
python3 scripts/configured_imagegen.py probe
```

输出 `"ok":true` 就是通了；它只显示是否可用，不会打印地址和密钥。如果你的 Codex 已经通过兼容接口出图，不需要这一步。

## 参数参考

| 参数 | 取值 |
|---|---|
| `--mode` | `top-bottom` 上下对照 · `left-right` 左右对照 · `design-only` 只要设计 · `wallpaper-pack` 四端壁纸；可多选 |
| `--size` | `auto` 智能推荐 · `source` 跟随原图 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 准确像素如 `2160x3840`；可多选 |
| `--text` | `prompt` 模型按照片写 · `exact` 用你的原文（配合 `--copy "…"`） · `none` 不要文字 |
| `--locale` | 文字语言，如 `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 四张风格连贯 · `independent` 四张各自独立 |
| `--wallpaper-size` | 指定设备像素，如 `phone=1440x3200,desktop=3840x2160` |
| `--out` | 换一个输出根目录（默认 `~/Desktop/xxd/xxd-panel-366/`） |
| `--prefs` | `last` 沿用上次 · `edit` 在上次基础上改 · `new` 重新选 · `off` 这次不记住 · `clear` 清除记录 |

- 参数齐全时不再提问，缺什么只问什么。`photo.jpg` 换成文件夹路径就是批量。
- 多选会逐个生成：2 种模式 × 3 种比例 = 6 张，每张都按自己的画布重新构图，不是裁出来的。
- 对照图严格 50:50：通常模型只画设计那一半，再由脚本把原照片原样拼上，所以分界在正中、原照片不会被改。
- 文件名形如 `source-001-street-top-bottom-3x4-1152x1536.png`，全部平铺在一个任务文件夹里。
- 只记住版式、尺寸、文字方式和语言这些设置，不记照片、文案和密钥。

<!-- xxd-readme-ads:start -->
## 关于 XXD

XXD 是小小东品牌名的缩写，本项目由小小东创建并维护：[@xiaoxiaodong01](https://x.com/xiaoxiaodong01)。

## 小小东多端会员 · 699 元/年

> **广告与商业信息声明：** 以下二维码、会员与付费服务链接属于小小东的广告信息。是否扫码或购买完全自愿，不影响本项目的访问与使用。

一次年费，同时开通三项会员权益：**知识星球 + 小小东成员提示词库 + 全部 将军总指挥 Skills 会员**。三项权益合并在同一份会员中，无需分别购买。

<!-- xxd-panel-command-system:start -->

### Skills 如何协作

| 层级 | 包含内容 | 用途 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 识别可用的编号 Skills，按图片、主题和用途推荐，并组织多风格试稿与批量任务。 |
| **Soldier** | `xxd-panel-NNN` | 每个编号执行自己的原始提示词与审美，完成 General 分派的具体任务。 |

<!-- xxd-panel-command-system:end -->

### 会员权益

1. **微信一对一 AI 学习与项目答疑**
   扫描下方二维码，添加小小东微信，围绕 AI 学习、工具使用和实际项目进行一对一沟通，获得答疑与建议；代表性问题将整理为会员内容。
2. **持续更新的成员提示词库**
   [小小东成员提示词库](https://vip.xiaoxiaodong.ai/)当前约有 14 万条提示词，会持续整理和扩充。
3. **全部 将军总指挥 Skills 与使用答疑**
   一份会员覆盖全部 将军总指挥 Skills；使用过程中遇到问题，可以获得相应的使用说明与答疑。
4. **高频刚需优先处理**
   会员提出的高频、刚需提示词与 Skills 需求，会优先评估和开发。

### 如何开通

- 可在[成员网站](https://vip.xiaoxiaodong.ai/)自助开通。
- 也可以扫描下方二维码，添加小小东微信，进行一对一沟通并获得开通协助。

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="联系小小东" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 许可证

**非商用免费，商用必须单独授权。** 本项目（Skill、原始提示词、脚本和文档）采用 [PolyForm Noncommercial 1.0.0](LICENSE)，源码公开，但不属于 OSI 定义的开源软件。

- **免费：** 个人学习和兴趣创作；用自己的照片出图，自己留存或发在个人账号上分享（广告、商单、带货除外）；非商用地修改和转发，须附上 LICENSE。
- **个人商用需要授权：** 接单给客户出图、广告和带货内容、小批量周边、付费课程或社群。一般可以谈，以作者的书面确认为准。
- **机构使用必须签协议：** 公司、工作室、MCN、品牌方等的任何商业使用，包括内部使用，以及集成进 App、网站、SaaS 或 API。
- **不授权：** 转卖、改名或打包重新发布 Skill、提示词或样张。
- 小小东会员不包含商业授权。样张里的原照片版权归各自拍摄者，只作展示。

申请商用：扫码加小小东微信，注明「商用授权」。完整规则和二维码见 [商业授权说明](COMMERCIAL.md)。
