# 500行代码学会Rust
[![crate_version](https://img.shields.io/crates/v/rtd-tutorial)](https://crates.io/crates/rtd-tutorial)
[![crate_downloads](https://img.shields.io/crates/d/rtd-tutorial?label=Crate%20Downloads&color=blue)](https://crates.io/crates/rtd-tutorial)
[![license](https://img.shields.io/crates/l/rtd-tutorial?color=red)](https://github.com/cuppar/rtd/blob/master/LICENSE)

[English](https://github.com/cuppar/rtd/wiki) | 中文

> (本教程正在开发中，开发过程中未完成的部分会用[TODO]标出)

# 结果预览
你可以[预览](https://github.com/cuppar/rtd/blob/master/readme_zh.md#500%E8%A1%8C%E4%BB%A3%E7%A0%81%E5%AD%A6%E4%BC%9Arust)通过本教程你可以得到什么。

# 为什么要学Rust
- 性能/安全/生产效率，众多编程语言在这三者的权衡中，都只能取其二去其一，但Rust鱼与熊掌兼得
- Linux kernel从来只认C语言，Rust创造了历史，成为历史上第一门[进入linux kernel](https://docs.kernel.org/rust/index.html)的官方非C语言
- [微软正在用Rust重写部分Windows内核](https://www.thurrott.com/windows/282471/microsoft-is-rewriting-parts-of-the-windows-kernel-in-rust)
- 世界一流的开发体验和工具链，Rust是我用过开发体验最好的语言，没有之一
  - `rustup` Rust 自身和相应工具链的安装/升级/多版本等功能，一键管理
  - `cargo` Rust 的项目依赖/构建/单测/集成测试/发布/更新，一键管理
  - `rustfmt` Rust 的官方格式化工具，再也不用为括号和换行进行“圣战”
  - `rustdoc` Rust 的自动文档生成工具，代码写完，文档就写完
- 最重要的一点是: Safe Rust 编译通过 == 无BUG(无悬停指针/悬停引用/内存泄漏，逻辑BUG除外)

# 为什么通过RTD学习Rust
- 简洁，用500行代码的教程教会你Rust中80%最常用的知识
- `Learning by doing` 比只看不做，只读不写，有着更高的知识留存率
- Rust 拥有世界一流的文档和教程，但如果你是Rust初学者，你可能会听说过Rust `陡峭的学习曲线` ，比如我自学到能写出这份教程，至少花了每天5小时以上，持续2个月以上的学习时间，并且，我只学到了看过知识的不到一半，在我制作这份教程的过程中，我对一些知识点的理解也在逐渐深化，通过跟随RTD完成一个小项目，熟悉了Rust中最常用的功能后，再去阅读Rust优秀且厚厚的 `圣经` ，会显得更加游刃有余。优秀的Rust资料包括但不限于：
  - [Rust The Book](https://doc.rust-lang.org/book/): Rust圣经
  - [Rust By Example](https://doc.rust-lang.org/rust-by-example/): Rust各知识点的例子
  - [Rustlings](https://github.com/rust-lang/rustlings/): Rust练习集
- 如果你已经阅读过以上的一部分资料，那么你会能更加容易的跟随RTD教程，但那不是必须的，我会假设你对Rust一无所知

# 前置知识
- 熟悉任意一门编程语言的简单编程经验，知道什么是`变量`，`条件`，`循环`，`作用域`等
- 了解一些简单的计算机基础知识，比如知道什么是`主存(内存)和辅存(硬盘)的区别`，`简单的数据结构，如数组`等

# 谁适合学
简单来说，熟悉任意一门编程语言的任何人，尤其是以下一些领域内的工程师：
- 前端开发, 前端的未来是Web，Web的未来是WebAssembly, Rust是目前最适合WebAssembly开发的语言。
- 后端开发，Rust `无所畏惧的并发`，`与C比肩的性能` 和 `形式化验证的内存安全/线程安全` 哪个后端不爱？
- 系统开发，Rust 终将超越C语言。
- 嵌入式开发，Rust 的又一主场。
- 区块链开发，市场上你能找到的绝大多数区块链都在使用Rust
- 其他任意需要高安全/高性能的场景开发人员

# 谁不适合学
- 编程初学者，Rust不适合作为第一门语言入门编程
- **特别说明**: 过于精通某一特定语言的工程师，在初学Rust时，需要抛开脑中定型的观念。因为Rust由于其某些突破式的创新特性，使得其与主流的大部分编程语言都有不小的差异，如果过于精通某种特定语言，难免带入某些既有观念，容易引起疑惑

# 教程说明
- 假设读者关于Rust一无所知，教程中每一个Rust相关的新概念第一次出现时，我都会停下来解释，不会假设你有相应背景知识
- 每一章都有完整该章节代码，可以直接运行
- 游戏式学习，分为两条线，主线和支线
  - 主线：完成RTD CLI App
    - 只求会用，对某些高级概念不做深入探究，保证你能轻松把应用做出来
  - 支线：过程中遇到的某些Rust知识点或计算机科学概念的扩展阅读
    - 通常解释原理
    - 为什么这样设计
    - 作了哪些权衡
    - 有什么优缺点等

支线扩展阅读会以:
> 扩展阅读: [XXX]()

的形式链接到 `[zh]ext_01_xxx` 格式的页面(教程编写初期大概率是[TODO])