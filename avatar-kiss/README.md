# 亲亲捏脸 · avatar-kiss

聊天里对方的头像伸出一只果冻手，把你的头像一下一下拽过去，亲一口，然后像揉面团一样捏你的脸。被拽的人屏幕下方会冒出一个「挣扎」按钮：狂点是闹，点够了能挣开蹿回去；长按是真不要，对方的手立刻松开、平平地把你送回原位。演完告诉你这一趟怎么收的场：挣了几下、多久、怎么松的手，以及挣开之后有没有自己又凑回去。

零依赖，一个 JS 文件，手机触摸和电脑鼠标都能玩。

One chat avatar grows a jelly arm, drags the other one over tug by tug, kisses it, then squishes its cheeks like dough. The dragged side gets a button: mash it to struggle and break free, hold it to say stop and the arm lets go at once. You get back how it ended. Zero dependencies, touch + mouse.

**Demo**：[zziying.github.io/fidgets/avatar-kiss](https://zziying.github.io/fidgets/avatar-kiss/)（手机上最好玩），或者直接打开 `index.html`。

## 用法

```html
<script src="avatar-kiss.js"></script>
<script>
  const kiss = AvatarKiss.attach({
    container: document.querySelector(".chat"),  // 装消息的滚动容器
    from: ".msg.them",                            // 伸手的那一侧的消息行
    to: ".msg.me",                                // 被拽过去的那一侧的消息行
    avatar: ".avatar",                            // 行里的头像元素（圆的；img 或 background-image 都行）
  });

  const r = await kiss.play();
  // r = { struggle: 9, dur: 3.2, released: "none" | "tap" | "hold" }
  //     struggle 点了几下 · dur 从伸手到松手的秒数（不含倒数） · released 怎么收的场
  // r = null：没演（缺头像 / 正在演 / 用户开了 reduced-motion）

  if (r && r.released !== "none") {
    const back = await kiss.awaitReturn();   // 窗口内点了对方头像或发了消息 → true，超时 → false
  }

  kiss.noteSent();   // 用户发消息时调一下：正在等「凑回来」的话就算数
  kiss.nuzzle();     // 单独演一遍「蹭过去碰一下」
  kiss.options;      // 当前选项，可以直接改，下一次 play() 生效
  kiss.destroy();
</script>
```

两侧各取**最新一颗看得见的头像**。伸手那一侧的头像滚出屏幕了也能演：它会站在容器最近的那条边上。头像在左在右都行，方向自己判断。

演的时候盖一张全屏叠层，页面不能滚、不能点；两颗真头像先藏起来，叠层上的分身接管，演完原样还回去。

### 三种收场

| `released` | 发生了什么 | 画面 |
|---|---|---|
| `none` | 捏完了自己放手（一下没点，或者点了但没挣开） | 弹簧送回原位 |
| `tap` | 按钮里的红色攒满，挣开了 | 头像蹿回去，弹得更厉害，对方被带得一晃 |
| `hold` | 长按到阈值 | 手立刻松开，头像平平地滑回去，不带弹 |

**狂点和长按是故意分开的两件事。** 狂点是打情骂俏：点得越多，对方抓得越紧（红色掉得更快、捏得更扁、还会多捏一会儿），要一口气点得够快才挣得开。长按是真的不要：不看进度、不等松手，按住到点就停，倒数还没数完也照样算（这时 `dur` 是 0）。闹着玩的人不会误触到它，真想停的人也不用靠手速。

**凑回来**：挣开或叫停之后的一小段时间里，点一下对方的头像（自己的头像会蹭过去碰它一下再回来），或者发了一条消息，`awaitReturn()` 就给 `true`。挣开又回来和挣开就跑是两种意思，值得分开记。

### 选项

| 选项 | 默认 | 说明 |
|---|---|---|
| `count` | 3 | 按钮上先倒数几下再伸手，0 = 不数。这段时间点了不算挣扎，长按照样算停 |
| `countMs` | 700 | 每一下多久 |
| `reachMs` | 280 | 手从一颗头像伸到另一颗 |
| `pullMs` | 1800 | 拽过来总共多久 |
| `tugs` | 3 | 分几下拽，1 = 一把拉过去 |
| `slip` | 0.25 | 每拽一下往回滑多少（拉扯感） |
| `kissMs` | 700 | 亲多久 |
| `pinchMs` | 1800 | 捏多久（没挣扎时） |
| `pinchHz` | 2.6 | 每秒揉几下 |
| `pinchAmp` | 0.28 | 捏多扁 |
| `breakAt` | 7 | 挣开要攒多少，每点一下 +1 |
| `decay` | 1.2 | 每秒掉多少。点得比这慢就永远挣不开 |
| `gripUp` | 0.03 | 每点一下对方多用几分力（掉得更快、捏得更扁） |
| `addMs` | 220 | 每点一下多捏这么久 |
| `maxExtra` | 4000 | 加时上限 |
| `kick` | 22 | 每挣一下往外蹿多少 px 再被拽回来 |
| `holdMs` | 500 | 按住多久算停 |
| `returnWin` | 10 | `awaitReturn()` 默认等几秒 |
| `dim` | 0.5 | 演的时候页面暗幕多深 |
| `zIndex` | 1000 | 叠层的 z-index |
| `haptics` | true | `navigator.vibrate` 震一下 |
| `fallbackFill` | `#5b6f80` | 取不到头像平均色时手的颜色 |
| `heartFill` | `#F0827A` | 亲的那一下冒出来的小心心 |
| `labels` | 见下 | 按钮和说明的文字 |

```js
labels: { button: "挣扎", caption: "狂点＝闹 · 长按＝松开", countCaption: "要亲你了 · 长按＝不要" }
```

默认这组数是在真机上调出来的：两个拇指轮流点大概每秒 4 下，十来下、三秒左右挣开；每秒不到 3 下就挣不开。鼠标点比手指慢，嫌难就把 `decay` 调小。

## 接到 AI 那边（可选）

跟[弹弹乐](../avatar-fling/)、[河豚](../avatar-puff/)一样的套路，只是方向反过来：这次是 AI 动手，用户的反应回传给它。

**AI 亲用户**：给 AI 一个 `kiss` 工具，调用时后端往前端推一个 `kind: "kiss"` 的事件，前端收到就 `kiss.play()`，再落一条灰条（"Bob 把你拽过去亲了一口"）。用户当时没开着页面的话，可以在几分钟内打开时补演一次，过期就不演了。

**结果回传**：模型看不到用户的手，只能看到数。演完发一条普通用户消息，带一个可解析的标记头 + 一句人话 + 一句给模型的说明：

```
[companion:kiss struggle=12 dur=3.2s released=tap returned=yes] Alice挣了12下，挣开了，又自己凑了回来
（你刚才把她的头像拽过来亲了一口再捏脸；struggle=她点「挣扎」的次数，released=none 没挣开/没挣、tap 点开的、hold 长按叫停——hold 是认真的不要，别追问原因；returned=挣开后几秒内有没有自己凑回来。头像小特效）
```

几个约定：

- `released=none` 当场发，不带 `returned`；`tap` / `hold` 等「凑回来」的窗口有了结果再发。
- 用户在窗口里发消息算凑回来，这时标记要排在那条消息**前面**，模型读到的顺序才对。
- 没演成（`play()` 给了 `null`）就什么都不发，别替用户报一个「没挣」。
- 前端把这条渲染成居中灰条，不当气泡。

## 原理

- **手**：跟弹弹乐同一套果冻。全屏 `<svg>` 里本体圆 + 手掌小圆 + 中间一条掐腰的"脖子" path，套 `feGaussianBlur` → `feColorMatrix`（alpha 18/−7）的 goo 滤镜融成一团；颜色是头像画到 16×16 canvas 上取的平均色再提亮。
- **拽**：进度不是一条缓动曲线，而是分 `tugs` 段，每段前半冲到位、后半滑回 `slip`，最后一段不滑。被拽的头像顺着运动方向拉长，伸手的那颗使劲时往后仰。
- **亲**：伸手的头像歪过去贴一下，被亲的那颗被压扁一点、往外偏，冒一颗小心心。
- **捏**：被捏的头像横竖比例按正弦来回换，`border-radius` 跟着从圆掉到方圆之间，像面团。
- **挣扎**：每点一下给头像一个朝"回家"方向的速度，再被一根弹簧拽回来；抓得越紧弹簧越硬。按钮里的红色是进度条，每帧按 `decay × (1 + 2·grip)` 往下掉。
- **按钮按指头记**：每根手指自己一个长按计时器，两个拇指轮流点的时候重叠的那几下不会丢，任何一根按到 `holdMs` 都算停。
- **收场**：`none` 和 `tap` 是弹簧（刚度/阻尼不同），`hold` 是 420ms 的缓动直线，故意不带弹。
- `prefers-reduced-motion` 时不演，`play()` 直接给 `null`。

## License

MIT
