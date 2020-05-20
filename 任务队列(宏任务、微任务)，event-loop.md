参考文献：
> [杨敬卓-event loops](https://github.com/aooy/blog/issues/5)
> [IMWeb went-JavaScript任务队列的执行](https://imweb.io/topic/5a27610da192c3b460fce29f)

### 定义：
- 原文：`To coordinate events, user interaction, scripts, rendering, networking, and so forth, user agents must use event loops as described in this section. Each agent has an associated event loop, which is unique to that agent.`
- 翻译：为了协调事件，用户交互，脚本，渲染，网络等，用户代理必须使用本节所述的`event loop`。
- exp：`click`事件、`render element`、网络请求

### 知识点：
- [ECMAScript](https://tc39.github.io/ecma262/) 中没有`event loops`，`event loops`是在 [HTML Standard](https://html.spec.whatwg.org/#event-loops)定义的。
- `event loops` 规范中定义了浏览器何时进行渲染更新，了解它有助于性能优化。


### 执行过程
##### 执行过程1：

> [杨敬卓-event loops](https://github.com/aooy/blog/issues/5): 在规范的[Processing model](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model)定义了`event loop`的循环过程：
一个event loop只要存在，就会不断执行下边的步骤：

1. 在tasks队列中选择最老的一个task,用户代理可以选择任何task队列，如果没有可选的任务，则跳到下边的microtasks步骤。
2. 将上边选择的task设置为[正在运行的task](https://html.spec.whatwg.org/multipage/webappapis.html#currently-running-task)。
3. Run: 运行被选择的`task`。
4. 将`event loop`的[currently running task](https://html.spec.whatwg.org/multipage/webappapis.html#currently-running-task)变为null。
5. 从task队列里移除前边运行的task。
6. Microtasks: 执行[`microtasks`任务检查点](https://html.spec.whatwg.org/multipage/webappapis.html#perform-a-microtask-checkpoint)。（也就是执行`microtasks队列`里的任务）
7. 更新渲染（Update the rendering）...
8. 如果这是一个`worker event loop`，但是没有任务在task队列中，并且[WorkerGlobalScope](https://html.spec.whatwg.org/multipage/workers.html#workerglobalscope)对象的closing标识为true，则销毁event loop，中止这些步骤，然后进行定义在[Web workers](https://html.spec.whatwg.org/multipage/workers.html#workers)章节的[run a worker](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker)。
9. 返回到第一步。

总结：event loop会不断循环上面的步骤，概括说来：
* `event loop`会不断循环的去取`tasks队列`的中**最老的一个任务**推入栈中执行，并在当次循环里**依次执行并清空** `microtask队列`里的任务。
* 执行完`microtask`队列里的任务，有**可能**会渲染更新。（浏览器很聪明，在**一帧**以内的多次`dom变动`浏览器不会立即响应，而是会**积攒**变动以最高60HZ的频率更新视图）

##### 执行过程2：

> [IMWeb went-JavaScript任务队列的执行](https://imweb.io/topic/5a27610da192c3b460fce29f)

1. 选择最早的任务
2. 设置事件循环中当前任务为上一步中选择的任务
3. 执行该任务
4. 将事件循环中的当前任务重新设置为空
5. 将主线程(task队列)中执行的任务移除
6. 执行Microtask中的任务
7. 执行页面渲染步骤，更新UI
8. `worker`任务单独处理
9. 从1开始循环

