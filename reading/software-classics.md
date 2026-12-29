# 软件工程经典选读

这些短文、演讲和书放上十年依然成立。日常写代码碰到设计绕不过来、状态互相打架、命令行用着别扭或者界面显得杂乱时，顺着对应的主题挑一两篇翻翻，往往能很快看清根因。

## 设计与状态建模

- **[Simple Made Easy](https://www.youtube.com/watch?v=SxdOUGdseq4)**（[演讲逐字稿](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/SimpleMadeEasy.md)）· Rich Hickey · 约 60 分钟
  把“简单（Simple）”和“顺手（Easy）”彻底拆开，帮你看清顺手打补丁是如何把原本独立的职责越缠越死的。
- **[Notes on Programming in C](https://doc.cat-v.org/bell_labs/pikestyle)** · Rob Pike
  开头的五条编程原则极短极准，最核心的一句是：数据结构选对了，算法和逻辑往往自然就顺了。
- **[Making Impossible States Impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8)** · Richard Feldman · 约 28 分钟
  半小时讲清怎样用类型和状态机把非法状态挡在编译期，思路直接通用 TypeScript 等主流语言。
- **[Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)** · Alexis King
  在最外层边界一次性把外部输入解析成合法类型，让下游代码干净清爽。
- **[Write code that is easy to delete, not easy to extend](https://programmingisterrible.com/post/139222674277/write-code-that-is-easy-to-delete-not-easy-to)** · Tef
  少为假想的未来叠抽象；好模块的标准是旧方案站不住时，能整块干净拔掉重写。
- **[A Philosophy of Software Design（Talks at Google）](https://www.youtube.com/watch?v=bmSAYlu0NcY)** · John Ousterhout · 约 60 分钟
  聊深模块与浅模块、战略式设计与补丁堆砌，以及怎样通过更好的接口设计把异常消化在源头。

## 故障、命令行与同步

- **[How Complex Systems Fail](https://how.complexsystems.fail/)** · Richard Cook · 4 页
  十八条简短论断，说明为什么真实复杂系统常态运行在降级态里，很适合建立对故障与恢复的直觉。
- **[Command Line Interface Guidelines](https://clig.dev/)**
  写命令行工具时手边的实用参考，覆盖参数约定、输出控制、帮助文案、退出码和信号处理。
- **[Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)** · AWS Builders' Library
  讲透网络超时、重试雪崩和带抖动的指数退避。
- **[Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)** · Stripe
  写操作如何靠幂等键扛住弱网、超时和重复提交。
- **[Scaling the Linear Sync Engine](https://www.youtube.com/watch?v=Wo2m3jaJixU)**（[文章版](https://linear.app/blog/scaling-the-linear-sync-engine)）· Tuomas Artman
  看成熟团队怎样做到本地优先、离线不丢稿以及界面零闪烁。

## 产品品味与交互细节

- **[Ten Principles for Good Design](https://www.vitsoe.com/us/about/good-design)** · Dieter Rams
  最常回味的四句标准：诚实、不打扰、把细节做到头、尽量少设计。
- **[Inside Linear: Building with taste, craft, and focus](https://www.youtube.com/watch?v=4muxFVZ4XfM)**（[逐字稿](https://www.lennysnewsletter.com/p/inside-linear-building-with-taste)）· Karri Saarinen
  讲小团队怎样在日常节奏里把质量磨出来，把细节融入每一次提交。
- **[Invisible Details of Interaction Design](https://rauno.me/craft/interaction-design)** · Rauno Freiberg
  带交互演示的长文，拆解顺手自然的界面背后那些容易被忽略的小细节。
- **[Web Interface Guidelines](https://vercel.com/design/guidelines)** · Vercel
  前端提 PR 前顺手核对交互和无障碍细节的实用清单。

## 四本值得通读的书

- *A Philosophy of Software Design*（John Ousterhout）：薄书，一两天能翻完，对治浅抽象和补丁堆砌很有帮助。
- *Refactoring UI*（Adam Wathan & Steve Schoger）：适合工程师周末翻完，快速建立排版层级、留白和对比度的直觉。
- *The Design of Everyday Things*（Don Norman）：精读前两章就很有收获，讲透交互直觉和防呆设计。
- *Designing Data-Intensive Applications (DDIA)*（Martin Kleppmann）：重点看数据模型、复制一致性和分布式系统里的各类局部故障。
