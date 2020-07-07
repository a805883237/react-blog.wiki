## 参考文章：
> [前端基础进阶（七）：全方位解读this](https://www.jianshu.com/p/d647aa6d1ae6)

> [coffe1891/壹.2.3 彻底搞懂 this](https://github.com/coffe1891/frontend-hard-mode-interview/blob/master/1/1.2.3.md)


## 知识点
- **`this` 的指向，是在函数被调用的时候确定的。也就是执行上下文被创建时确定的。**
- 对象在声明时的 `this`，指向的是当前声明的上下文中。
- 如果调用者函数，被某一个对象所拥有，那么该函数在调用时，内部的`this`指向该对象。
- 如果函数独立调用，那么该函数内部的 `this`，则指向 `undefined`。但是在非严格模式中，当`this`指向`undefined`时，它会被自动指向全局对象。
- `call`, `apply`, `bind` 可以改变 `this`的指向，具体区别见 [JavaScript基础心法——call apply bind](https://github.com/axuebin/articles/issues/7)
- `new`操作符也会改变`this`指向。
- 如果在**严格模式**下，就绑定到`undefined`，**否则**绑定到**全局对象**。

- 箭头函数 **不遵守** `this`的四种指向规则，而是根据函数**定义时**的作用域来决定 `this` 的指向。何谓“定义时的作用域”？就是你定义这个箭头函数的时候，该箭头函数在哪个函数里，那么箭头函数体内的`this`就是它父函数的`this`。


#### 补充：`new`执行时干了什么？
1. 创建一个新的对象；
2. 将构造函数的this指向这个新对象；
3. 指向构造函数的代码，为这个对象添加属性，方法等；
4. 返回新对象。