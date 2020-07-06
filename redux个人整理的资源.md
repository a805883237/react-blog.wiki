
## Redux

### Redux 提供了一套类似 Flux 的单向数据流，整个应用只维护一个 Store，以及面向函数式的特性让它对服务器端渲染支持很友好.

_关于 Store：_

整个应用只有一个唯一的 Store
Store 对应的状态树（State），由调用一个 reducer 函数（root reducer）生成
状态树上的每个字段都可以进一步由不同的 reducer 函数生成
Store 包含了几个方法比如 dispatch, getState 来处理数据流
Store 的状态树只能由 dispatch(action) 来触发更改

_Redux 的数据流：_

action 是一个包含 { type, payload } 的对象
reducer 函数通过 store.dispatch(action) 触发
reducer 函数接受 (state, action) 两个参数，返回一个新的 state
reducer 函数判断 action.type 然后处理对应的 action.payload 数据来更新状态树

http://blog.csdn.net/aa3115386/article/details/52046705

[withRef = false] (Boolean): 如果为 true，connector 会保存一个对被包装组件实例的引用，该引用通过 getWrappedInstance() 方法获得。默认值为 false


### redux中，action 发送请求数据
reducers 负责初始化state值（initialState）以及发送数据
参数传递，强制性的，对象，元素，一定要弄好



## Redux 中文文档
https://github.com/camsong/redux-in-chinese
http://cn.redux.js.org/index.html

## reducer的写法（看一下如何处理LOAD，LOAD_SUCCESS，LOAD_FAILURE即可，ENDORSE也是一回事儿）：
https://github.com/erikras/react-redux-universal-hot-example/blob/master/src/redux/modules/widgets.js


### 解读redux工作原理（优，必读）
https://segmentfault.com/a/1190000004236064

### React + Redux 最佳实践 #1（优，必读）
https://github.com/sorrycc/blog/issues/1

### React + Redux 入坑指南 （优，必读）
https://yq.aliyun.com/articles/58700

### 该如何通俗易懂的理解 Redux？ （优，必读）
https://www.zhihu.com/question/41312576

### React + Redux 渲染性能优化原理（优，必读）
http://web.jobbole.com/88050/

### 基于Redux架构的单页应用开发总结（react。项目结构参考）
https://segmentfault.com/a/1190000006067018#articleHeader19

### 自己找的
https://css-tricks.com/learning-react-redux/


## dva , 代替redux
dva 是 framework，不是 library，类似 emberjs，会很明确地告诉你每个部件应该怎么写，这对于团队而言，会更可控。另外，除了 react 和 react-dom 是 peerDependencies 以外，dva 封装了所有其他依赖。

## [精解·必读 Redux 卍解]https://www.cnblogs.com/lovesueee/p/5199686.html

# 源码解读
https://github.com/CodingMeUp/some_notes/issues/12


# 超强 手写一个Redux，深入理解其原理
https://juejin.im/post/5efec81be51d4534942dd589