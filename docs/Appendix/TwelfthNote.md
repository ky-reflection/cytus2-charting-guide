# 从音游中的 12 分、24 分音符谈起：它们在乐理中存在吗？

在音乐游戏中，玩家经常会用“12 分音符”、“24 分音符”来描述密集节奏。这些表述是否在音乐理论体系中拥有明确的依据？

## 传统乐理中的节奏结构

现代的音乐记谱系统形成于 16 世纪。[音符时值](https://en.wikipedia.org/wiki/Note_value)表示音符的相对时长，通过音符头的纹理或形状、是否有符干以及是否有旗帜/连杆/钩/尾巴来表示。下表中的基本时值从全音符开始，依次减半。

| 美式术语           | 英式术语       | 全音符的比例 |
| ------------------ | -------------- | ------------ |
| Whole note         | Semibreve      | $1$          |
| Half note          | Minim          | $1\over2$    |
| Quarter note       | Crotchet       | $1\over4$    |
| Eighth note        | Quaver         | $1\over8$    |
| Sixteenth note     | Semiquaver     | $1\over16$   |
| Thirty-second note | Demisemiquaver | $1\over32$   |

>  一个没用的小知识：256 分音符叫 "demisemihemidemisemiquaver"

由此可见，在标准术语中，并不存在“1/12”或“1/24”等分割单位的音符称谓。

## “12 分”、“24 分”术语的来源

### 音游社群中的习惯用语

由于 X 分音符的意思是全音符时值的 X 分之一，直观地，将全音符等分为 12 或 24 份，对应的时值为 12 分音符和 24 分音符。

在音游玩家社区中，这个说法是很常见的。下图是 Cytus II 中的一屏 24 分。

![image-20250619184938764](./TwelfthNote.assets/image-20250619184938764.png)

### DAW 中的技术实现

在现代数字音频工作站（DAW）如 Ableton Live、Logic Pro、FL Studio 等软件中，节拍划分可精确至任意细分单位，例如 1/6、1/12、1/24、1/32 等。相关术语“12th note”、“24th note”在音序器中广泛使用，用于：

* 节奏量化（quantization）；
* 样本切分（sample slicing）；
* MIDI 事件对齐。

## 作曲与先锋音乐中的实际应用

### Cowell 的 New Musical Resources

Henry Cowell 在 1930 年发布了 New Musical Resources 一书，在书中，考威尔讨论了他在作品中使用的各种创新节奏和和声概念（以及其他仍完全是推测性的概念）。他谈到了泛音列及“它在音乐历史上所产生的影响，所有时代的许多音乐材料都与之相关，以及通过各种方式以多种不同方式应用其原理，可以组装出丰富的音乐材料调色板。”这本书在随后的几十年里对美国音乐先锋派产生了深远影响。

他在这本书中论证了节奏与谐波之间的数学对应关系，提出了一大堆很先锋的东西，其中包括本文关心的 12 分音符。他在作品如 *[Fabric](https://imslp.org/wiki/Fabric,_HC_307_(Cowell,_Henry))*（1920）中实际使用了这些非标准的音符时值，如下图所示，~~符号非常的乱七八糟~~。

![image-20250619175749405](./TwelfthNote.assets/image-20250619175749405.png)

你看，24 分音符一百多年前就有了。这种写法显著区别于传统的节奏体系，也使乐谱本身变得高度复杂和晦涩，我将其贴在本文最后。

### Thomas Adès: Traced Overhead

英国作曲家 Thomas Adès 在钢琴作品 [Traced Overhead](https://www.fabermusic.com/music/traced-overhead-2708/) 中使用了多种非常规拍号。看第一张图开头的 5/12 和第二张图最右侧的 11/12。分母 12 表示以全音符的十二分之一为单位，分子 5 和 11 分别表示一小节有多少个这样的单位。

![image-20250619181130767](./TwelfthNote.assets/image-20250619181130767.png)

![image-20250619181153078](./TwelfthNote.assets/image-20250619181153078.png)

### Jason Alder 关于 The Sixth Note 的讨论

在 Jason Alder 的博客文章 [The Sixth Note: Dealing with Irrational Time Signatures](https://www.jasonalder.com/blog/2014/06/04/the-sixth-note-dealing-with-irrational-time-signatures/) 中，作者尝试从演奏实践的角度梳理和解构这些非标准拍号的应用。他将这些拍号称作 irrational time signatures，即“无理拍号”。

这里的“无理”和数学上的无理数（如 $\sqrt{2}$）无关。5/6、7/12 当然都是有理数。特别之处在于，这些拍号的分母不是 2 的幂。

Alder 也指出，相比 Cowell 等先锋作曲家的系统性理论，这类写法在当代音乐中更多被视作表现手段，而非体系性的节奏架构。他建议演奏者以“等效时值换算”的方式处理这类节拍，即将其转译为可以与标准拍号对齐的比例结构，以便于阅读与演奏。

### Justeen Wheatley: The Use of Irrational Time Signatures

2019 年，Justeen Wheatley 提交的荣誉论文 [The Use of Irrational Time Signatures in Thomas Adès’ Works](https://www.researchgate.net/publication/339182496_The_Use_of_Irrational_Time_Signatures_in_Thomas_Ades'_Works) 对“无理拍号”（irrational time signatures）在当代先锋音乐中的运用，尤其是在英国作曲家 Thomas Adès 作品中的具体表现，进行了系统性的分析。该文在理论与实例之间架起了桥梁，对非标准节拍单位的理论根基、实践方式及其表达意图作出了深入阐释。

以 2/6、3/10 和 5/12 为例，它们的时值单位分别是全音符的六分之一、十分之一和十二分之一。即使只看分子相同的 2/6 和 2/4，在同一速度基准下，前者一小节的时长也只有后者的三分之二。

Wheatley 分析了 Adès 的多部作品（如 Traced Overhead、Piano Quintet 和 Totentanz）。其中，以下三种用途和我们讨论的节奏有关。

* 辅助阅读（Ease of Reading）：相比传统附点或复合拍号，使用诸如 2/6、3/10 更直接反映复杂的 tuplets（连音组），有时还能简化乐谱的连杆与节拍划分，使谱面更清晰。

* 制造混乱感（Tumultuous Passages）：在高潮段落中，通过不断变化的非标准拍号强化节奏不稳定感与结构张力。

* 节奏装饰（Rhythmic Ornamentation）：用于微妙地扭曲旋律节奏、延长短语、制造假象的加速与减速等，增强音乐表情。

有时，Adès 会省略连音的括号和数字，让演奏者从拍号的分母推断时值。回到开头的问题，音游玩家说的一个“12 分音符”，恰好和八分音符三连音中的一个音等长。5/12 这一小节容得下五个这样的时值，可以数成一组三连音再加两个同样长的音。分子 5 表示这一小节有五个时值单位，和五连音无关（参见 Wheatley 论文图 5 及第 77 页对《Totentanz》的分析）。

## 结语

术语虽未规范，实践已逐步确立。

虽然“12 分音符”“24 分音符”在传统乐理中没有术语规范，它们却早已在多个语境中获得实际功能。
从 DAW 到谱面，从玩家到作曲家，这些“非标准节奏单位”日益成为音乐语言的一部分，而不再只是辅助描述。

可以预见，未来的节奏理论体系将不得不面对这些“游离”于传统范畴之外的节奏实践，将其纳入更加包容的术语架构与教育体系中。

---

## 附：Fabric 全谱

![fabric1](./TwelfthNote.assets/image.png)

![fabric2](./TwelfthNote.assets/image-20250619180716914.png)

![fabric3](./TwelfthNote.assets/image-20250619180733360.png)


> 参考文献：
>
> 1. Faber Music - Thomas Adès: [Traced Overhead](https://www.fabermusic.com/music/traced-overhead-2708/score)
> 2. Jason Alder - [The Sixth Note: Dealing with Irrational Time Signatures](https://www.jasonalder.com/blog/2014/06/04/the-sixth-note-dealing-with-irrational-time-signatures/)
> 3. Wheatley, Justeen. [*The Use of Irrational Time Signatures in Thomas Adès’ Works*](https://www.researchgate.net/publication/339182496_The_Use_of_Irrational_Time_Signatures_in_Thomas_Ades'_Works). University of Melbourne (2019).
> 4. Cowell H. New musical resources[M]. Cambridge University Press, 1996.
