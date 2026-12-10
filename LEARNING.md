# 学习资料与两周练习

每次挑一篇或一段视频，拿今天的一份代码、一次交互或一个错误信息验证。先把一个问题做对，再扩阅读面。

## 值得反复读的八组

1. **数据结构先于代码。** [Rob Pike, Notes on Programming in C](https://doc.cat-v.org/bell_labs/pikestyle)：先把任务和状态组织对，很多分支会自然消失。
2. **Unix 小工具与职责。** [Basics of the Unix Philosophy](https://www.catb.org/~esr/writings/taoup/html/ch01s06.html)：读表示、静默、修复、最小惊讶；观察你的 CLI 能不能被人用也能被程序接起来。
3. **简单不等于顺手。** [Rich Hickey, Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/)：找一个“今天好改、明天四处牵连”的耦合，画出来再拆。
4. **把不合法的状态挡在边界。** [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) 和 [Making illegal states unrepresentable](https://fsharpforfunandprofit.com/posts/designing-with-types-making-illegal-states-unrepresentable/)：从未知输入构造你能信任的对象。
5. **模块要能被删掉。** [Write code that is easy to delete](https://programmingisterrible.com/post/139222674277/write-code-that-is-easy-to-delete-not-easy-to)：先隔开会变的东西，不为假想的第五种实现引入三层抽象。
6. **故障通常不是单一坏件。** [Richard Cook, How Complex Systems Fail](https://how.complexsystems.fail/)：在测试里加入一条“部分成功后发生第二处故障”的路径。
7. **品味有可以指给别人看的证据。** [Dieter Rams, Good Design](https://www.vitsoe.com/us/about/good-design)、[Paul Graham, Taste for Makers](https://www.paulgraham.com/taste.html)：改一个误导状态、删一个不必要的选项，比只换配色更值。
8. **把自己当使用者。** [Linear: Why is quality so rare?](https://linear.app/now/why-is-quality-so-rare) 和 [Command Line Interface Guidelines](https://clig.dev/)：完整重走安装到恢复，而不是只看第一屏像不像成品。

## 遇到具体问题再翻

- **模型与产品。** [Linear Method](https://linear.app/method)、[Notion 的 block 数据模型](https://www.notion.com/blog/data-model-behind-notion)。Notion 的启发是同一块内容如何组合，不是每个产品都要照搬 block。
- **界面与反馈。** [Web Interface Guidelines](https://vercel.com/design/guidelines)、[NN/g 错误信息](https://www.nngroup.com/articles/error-message-guidelines/)、[Evil Martians CLI 进度设计](https://evilmartians.com/chronicles/cli-ux-best-practices-3-patterns-for-improving-progress-displays)。
- **网络、重试、数据。** [AWS 超时与退避](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)、[Stripe 幂等 API](https://stripe.com/blog/idempotency)、[Ink & Switch Local-first](https://www.inkandswitch.com/local-first/)。
- **书。** John Ousterhout《A Philosophy of Software Design》读复杂度和模块；Don Norman《The Design of Everyday Things》读可理解性和反馈；《Refactoring UI》练视觉层级；《Designing Data-Intensive Applications》重点看数据模型、复制、事务与失败。

## 英文视频

- [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) · Rich Hickey：拆耦合。
- [A Philosophy of Software Design](https://www.youtube.com/watch?v=bmSAYlu0NcY) · John Ousterhout：找出浅模块。
- [Making Impossible States Impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8) · Richard Feldman：把状态设计成不容易互相打架。
- [Unix Pipeline](https://www.youtube.com/watch?v=bKzonnwoR2I) · Brian Kernighan：体会可组合的小工具。
- [Inside Linear](https://www.lennysnewsletter.com/p/inside-linear-building-with-taste) · Karri Saarinen：产品工艺与取舍。
- [Designing Fluid Interfaces](https://developer.apple.com/videos/play/wwdc2018/803/) · Apple WWDC：用实际使用来校准动画和反馈。
- [Inventing on Principle](https://worrydream.com/InventingOnPrinciple/) · Bret Victor：观察缩短反馈回路后工作怎样变化。
- [Scaling the Linear Sync Engine](https://www.youtube.com/watch?v=Wo2m3jaJixU) · Tuomas Artman：用实际数据流讨论同步，而不是用框架名代替设计。

## 两周练习

- **第 1–3 天：** 自己从零跑一次安装/授权/断线；修一个误导信息，或把失败后的正确下一步补齐。
- **第 4–6 天：** 对手头一条异步流程写五行状态例子，再用断网、重复请求或乱序实测其中一个反例。说清哪个状态由谁确认。
- **第 7–10 天：** 真机跑一个界面或终端入口。找一处能减的控件、一处缺的反馈；别按数量强减。
- **第 11–14 天：** 独立做完一条小需求，带上可复现的正常路径、失败路径和回退办法，给队友做三分钟演示。讲出你实际改变了哪个判断，而不仅是读了哪些资料。
