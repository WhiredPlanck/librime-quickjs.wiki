# 脚本编写指南
librime-quickjs 是 RIME 输入法引擎的一个插件，它为用户提供了使用 JavaScript 脚本语言扩展输入法的能力。如同知名的 librime-lua 插件（以下简称 lua 插件）一样，librime-quickjs（以下简称 quickjs 插件）旨在使用 JavsScript 成为为用户提供灵活多样功能的新选择。

同样，quickjs 插件提供了处理器（processor）、分段器（segmentor）、翻译器（translator）和过滤器（filter）四个功能组件的接口，有关它们的基本概念和工作流程，请参阅《RIME 输入方案设计书》中的[输入法引擎和功能组件](https://github.com/rime/home/wiki/RimeWithSchemata#%E8%BC%B8%E5%85%A5%E6%B3%95%E5%BC%95%E6%93%8E%E8%88%87%E5%8A%9F%E8%83%BD%E7%B5%84%E4%BB%B6)小节。

下面我们将以具体例子入手，了解如何编写脚本。

## 开始上手
总体大约分为三个步骤：编写代码、配置方案和部署生效。

以“输入日期”为例：

### 编写代码
与 lua 插件相似，quickjs 插件会读取总入口脚本文件 `rime.js`，其可位于 RIME 的用户文件夹或共享文件夹下。

我们想在输入特定关键字后，在候选项中得到日期。比如输入“date”，得到当前的日期。
这需要使用翻译器（translator），将我们的指定输入翻译为目标候选词。

在入口文件中，我们写入如下内容：
```javascript
import { SimpleCandidate } from 'rime-qjs'

function* dateTranslator(env, input, segment) {
    if (input == "date") {
        const date = new Date()
        yield new SimpleCandidate("date", segment.start, segment.end, date.toLocaleString())
    }
}

globalThis.qjsModules = {
    date_translator: dateTranslator
}
```
可以看到，和 lua 插件的编写形式基本相似。这里我们实现了一个名为 `dateTranslator` 的函数，它其实是 JavaScript 中的[生成器函数](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/function*)，其接受的参数为：

- `env`：环境变量（目前其属性只有 `nameSpace`）
- `input`：输入的原始编码
- `segment`：输入的编码分段

这个函数在判断到输入的原始内容为“date”后，新建了一个 [`Date`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Date) 对象，随后构造了一个 `SimpleCandidate` 对象，按顺序，其接受的参数为：

- `type`: 候选类型，可以为任何字符串，作为候选项的类型标识
- `start`, `end`: 编码开始和结束的位置，一般为 `segment.start` 和 `segment.end`
- `text`, `comment`（可选）, `preedit`（可选）：候选词文本、注释和预编辑文本

随后通过 `yield` 关键词将其生成发出。

除了使用 `Date` 对象，自 [`1f7a427`](https://github.com/WhiredPlanck/librime-quickjs/commit/1f7a4270cb9498bc9106ec78ec2ecf4013e4f5c2) 之后，你还可以从 `rime-qjs` 导入 `Datetime`，使用其 `format` 静态方法更灵活地取得格式化日期和/或时间。

```javascript
import { SimpleCandidate, Datetime } from `rime-qjs`
...
yield new SimpleCandidate("date", segment.start, segment.end, Datetime.format("YY-MM-dd HH:mm:ss"))
...
```

#### 全局模式和模块模式
quickjs 插件使用 [QuickJS](https://bellard.org/quickjs) 作为 JavsScript 运行时引擎，其支持 ES6 标准，因此可以使用 [`import`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/import) 从其他模块中导入类、函数或变量。

上述示例中，我们通过 `import` 将 `SimpleCandidate` 构造函数（和 `Datetime` 对象）从 `rime-qjs` 模块中导入。`rime-qjs` 是插件提供的模组，其中导出了 RIME 中各种类型的构造函及其需要的成员方法和属性。

凡在脚本中使用静态 `import` 静态导入，将自动进入**模块模式**。如上示例，该模式下，所有实现的功能函数必须显式添加（“挂载”）到 `globalThis.qjsModules` 对象中才能生效，对应属性名遵循蛇形命名。

如果使用动态 `import` 导入或不使用 `import` 导入的，将默认为**全局模式**，该模式下，无需进行“挂载”步骤。

### 配置方案
要使我们的翻译器生效，需要修改输入方案的配置文件（`*.schema.yaml`）。在配置文件中的 `engine/translators` 节点下，加入 `qjs_translator@date_translator`，如下所示：
```yaml
luna_pinyin.schema.yaml
-------------------------
...
engine:
  ...
  translators:
    ...
    - qjs_translator@date_translator
    ...
...
```
`qjs_translator` 为 quickjs 插件中翻译器功能组件的类名，表明我们要添加的是一个翻译器。`date_translator` 是一个“命名空间”，对应挂载到 `globalThis.qjsModules` 下的方法对应的属性名。

其余三个功能组件的类名为：`qjs_processor`（处理器）、`qjs_segmentor`（分段器）和 `qjs_filter`（过滤器）。

### 部署生效
之后，在 RIME 前端软件中进行“重新部署”，如无意外即可生效了。输入“date”，我们应该能看到第一个候选项形如“11/06/2024, 11:54:20 PM”（使用 `Date`）或是“2024-11-06 11:54:20”（使用 `Datetime`）。
