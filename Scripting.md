# 脚本编写指南
librime-quickjs 是 RIME 输入法引擎的一个插件，它为用户提供了使用 JavaScript 脚本语言扩展输入法的能力。如同知名的 librime-lua 插件一样，librime-quickjs 旨在使用 JavsScript 成为为用户提供灵活多样功能的新选择。

同样，librime-quickjs 提供了处理器（processor）、分段器（segmentor）、翻译器（translator）和过滤器（filter）四个功能组件的接口，有关它们的基本概念和工作流程，请参阅《RIME 输入方案设计书》中的[输入法引擎和功能组件](https://github.com/rime/home/wiki/RimeWithSchemata#%E8%BC%B8%E5%85%A5%E6%B3%95%E5%BC%95%E6%93%8E%E8%88%87%E5%8A%9F%E8%83%BD%E7%B5%84%E4%BB%B6)小节。

下面我们将以具体例子入手，了解如何编写脚本。