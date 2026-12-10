# 精选学习资料与 14 天实战

挑资料的原则只有一条：**不贪多、不列书单装点门面，只留真正能改掉写代码习惯和产品直觉的东西。**
读完任何一篇都不用写读后感——拿里面的原则，现场去改掉手头代码或界面里一个真实毛刺，才算真正读懂。

---

## 一、值得反复读、甚至背下来的 8 篇短文

篇幅都不长，建议每半年重翻一遍，内化成动代码前的本能反应：

1. **数据决定一切** — [Rob Pike, Notes on Programming in C](https://doc.cat-v.org/bell_labs/pikestyle)（重点背「5 Rules of Programming」）
   > *"Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident."*
   > 数据模型定对了，代码自然顺；数据模型错了，后面怎么打补丁都拧巴。

2. **Unix 十七条铁律** — [Eric S. Raymond, Basics of the Unix Philosophy](http://www.catb.org/~esr/writings/taoup/html/ch01s06.html)
   > 重点背 5 条：**Rule of Representation**（复杂逻辑折进数据结构）、**Rule of Silence**（没出事别乱喷噪音）、**Rule of Repair**（别吞真因，尽早清晰暴露）、**Rule of Least Surprise**（绝不反直觉）、**Rule of Simplicity**（先做减法）。

3. **分清「简单（Simple）」和「顺手（Easy）」** — [Rich Hickey, Simple Made Easy（演讲逐字稿）](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/SimpleMadeEasy.md)
   > 在旧脚本上顺手包个 `for` 循环是 *Easy*，收敛成清晰的单一守护进程才是 *Simple*。AI 写代码时代，最怕天天做 Easy、把系统越糊越死。

4. **在边界锁死合法状态** — [Alexis King, Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) & [Scott Wlaschin, Making Illegal States Unrepresentable](https://fsharpforfunandprofit.com/posts/designing-with-types-making-illegal-states-unrepresentable/)
   > 脏数据和错误只在入口解析一次，用类型和状态机让“老房变新房”“人数口径打架”“未知伪装成进行中”在代码里根本写不出来。

5. **好代码的标准是「容易删」** — [Tef, Write code that is easy to delete, not easy to extend](https://programmingisterrible.com/post/139222674277/write-code-that-is-easy-to-delete-not-easy-to)
   > 别为假想的未来叠三层抽象；好的边界是旧设计不行时，能整块干净拔掉重写。

6. **对复杂系统和故障的敬畏** — [Richard Cook, How Complex Systems Fail](https://how.complexsystems.fail/)（仅 4 页，18 条编号论断）
   > 真实系统常态运行在某种降级态里。系统在失败、降级和恢复时的表现，才决定真正的工程水位。

7. **品味是有清晰尺子的** — [Dieter Rams, Ten Principles for Good Design](https://www.vitsoe.com/us/about/good-design) & [Paul Graham, Taste for Makers](https://www.paulgraham.com/taste.html)
   > 必背 4 句 Rams：*Good design is honest / unobtrusive / thorough down to the last detail / as little design as possible.*

8. **把高质量练成日常习惯** — [Linear: Why is quality so rare](https://linear.app/now/why-is-quality-so-rare) & [Command Line Interface Guidelines](https://clig.dev/)
   > 前一篇治心态（质量不是最后一周抽空抛光的，是每次提交都不放过毛刺攒出来的）；后一篇是 CLI 圣经，半天读完就能立刻把命令行体验拉升一个档次。

---

## 二、10 个值得反复看的英文视频（链接均已核实）

时间紧的话，优先看完加粗的 **前 3 个**（总共不到 3 小时）：

### 软件设计与状态建模
1. **[Simple Made Easy](https://www.youtube.com/watch?v=SxdOUGdseq4)** · Rich Hickey（约 60 分钟，**必看第一名**）— 彻底讲透解耦与反补丁思维。
2. [A Philosophy of Software Design](https://www.youtube.com/watch?v=bmSAYlu0NcY) · John Ousterhout（Talks at Google，约 60 分钟）— 补丁式开发 vs 战略式设计、深模块 vs 浅模块、从源头消灭异常。
3. **[Making Impossible States Impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8)** · Richard Feldman（约 28 分钟，**必看**）— 半小时治好状态打架，思想完全通用 TypeScript。
4. [Unix Pipeline](https://www.youtube.com/watch?v=bKzonnwoR2I) · Brian Kernighan（Computerphile，约 11 分钟）— Unix 缔造者之一亲讲为什么好工具要小、清晰、可组合。

### 产品品味、交互直觉与反馈回路
5. **[Inside Linear: Building with taste, craft, and focus](https://www.youtube.com/watch?v=4muxFVZ4XfM)**（[文字逐字稿](https://www.lennysnewsletter.com/p/inside-linear-building-with-taste)）· Karri Saarinen（**必看**）— Linear CEO 讲团队如何守住品味、克制做减法。
6. [Designing Fluid Interfaces](https://developer.apple.com/videos/play/wwdc2018/803/) · Apple WWDC 2018（Session 803，约 60 分钟）— 交互设计封神之作，看懂什么叫自然、可预期、有物理感的界面。
7. [Inventing on Principle](https://www.youtube.com/watch?v=EGqwXt90ZqA) · Bret Victor（约 54 分钟）— 讲透创作者为什么必须拥有即时反馈回路（不吃自己狗粮永远做不出好产品）。
8. [Refactoring UI 实战改版频道](https://www.youtube.com/channel/UCxqiDtkXtOCNJdckODHk9YA) · Steve Schoger（每集约 15 分钟）— 现场把粗糙的工程师界面一步步改干净，对前端/全栈见效最快。

### 同步引擎与本地优先
9. [Scaling the Linear Sync Engine](https://www.youtube.com/watch?v=Wo2m3jaJixU) · Tuomas Artman（Linear CTO）
10. [Unexpected benefits of going local-first](https://www.youtube.com/watch?v=VLgmjzERT08) · Tuomas Artman（Local-First Conf）— 看顶级团队怎么做到客户端零闪烁、不丢稿，同时让研发跑得更快。

---

## 三、遇到具体问题再翻的英文博客与好书

- **产品克制与统一数据模型**
  - [Linear Method](https://linear.app/method)
  - [Linear — Rethinking the startup MVP](https://linear.app/blog/rethinking-the-startup-mvp)
  - [Notion — The data model behind Notion's flexibility](https://www.notion.so/blog/data-model-behind-notion)
- **界面、交互、报错与 CLI 细节**
  - [Rauno Freiberg — Invisible Details of Interaction Design](https://rauno.me/craft/interaction-design)
  - [Vercel — Web Interface Guidelines](https://vercel.com/design/guidelines)（直接当 PR 检查表用）
  - [NN/g — Error Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/)
  - [Evil Martians — CLI UX best practices: 3 patterns for improving progress displays](https://evilmartians.com/chronicles/cli-ux-best-practices-3-patterns-for-improving-progress-displays)
- **Unix、网络重试、幂等与本地优先**
  - [The Art of Unix Programming — Rule of Least Surprise](https://www.catb.org/~esr/writings/taoup/html/ch11s09.html)
  - [The Grug Brained Developer](https://grugbrain.dev/)
  - [AWS Builders' Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
  - [Stripe — Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)
  - [Linear — Scaling the Linear Sync Engine（文章版）](https://linear.app/blog/scaling-the-linear-sync-engine)
  - [Ink & Switch — Local-first software](https://www.inkandswitch.com/local-first/)
- **4 本高回报必读书**
  - *A Philosophy of Software Design*（John Ousterhout，薄书，两天读完，专治补丁堆砌）
  - *Refactoring UI*（Adam Wathan & Steve Schoger，周末翻完，快速校准基础 UI 审美）
  - *The Design of Everyday Things*（Don Norman，精读前两章，建立交互直觉与心智模型）
  - *Designing Data-Intensive Applications (DDIA)*（Martin Kleppmann，重点看数据模型、复制一致性与分布式故障）

---

## 四、14 天边看边练节奏

每看完一组材料，就在手头真实任务里落地至少 2 条原则：

- [ ] **Day 1–3（命令行、报错与管道底线）**
  - 看视频：*Unix Pipeline* + *Simple Made Easy*
  - 读文章：`clig.dev` + `AWS Timeouts & Retries` + `Stripe Idempotency` + `NN/g Error Messages`
  - 实战：挑一个手头的脚本、连接器或接口，清掉所有噪音输出，补全超时、退避重试、人话报错和 `status / stop` 闭环。
- [ ] **Day 4–6（数据模型与状态机）**
  - 看视频：*Making Impossible States Impossible* + *A Philosophy of Software Design*
  - 读文章：`Notion Data Model` + `Making Illegal States Unrepresentable` + `Parse, don't validate`
  - 实战：给手头一条异步或交互流程先写 5 行状态表，修掉至少一处“未知被当成失败/进行中”或“同一数据多处打架”的逻辑。
- [ ] **Day 7–10（产品品味与界面减法）**
  - 看视频：*Inside Linear* + *Designing Fluid Interfaces* + *Refactoring UI* 2 集
  - 读文章：`Linear Method` + `Why is quality so rare` + `Vercel Web Interface Guidelines` + `Rauno Interaction Design`
  - 实战：拿 `Vercel Guidelines` 对照自己负责的界面做一轮减法，删掉冗余控件和对齐/浮层毛刺，并在真实手机/平板上完整走一遍。
- [ ] **Day 11–14（系统观与完整 Ownership）**
  - 看视频：*Scaling the Linear Sync Engine* + *Inventing on Principle*
  - 读文章：`Basics of the Unix Philosophy` + `How Complex Systems Fail` + `Write code that is easy to delete`
  - 实战：独立走完一个需求的全流程——先写清对象模型和状态表，跑完脏环境自测，提 PR 前先让独立 AI 挑刺，最后 3 分钟现场 Live Demo 一次过关。
