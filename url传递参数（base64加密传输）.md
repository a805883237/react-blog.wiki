> 参考 [JavaScript通过URL传递复杂参数](https://www.jianshu.com/p/1ee9622938a8)


## 整体思路：
对需要传递的 `对象` 进行 `JSON.stringify`转成字符串，为`兼容中文`情况增加 `encode` 编码。在通过 `window.btoa` 方法将`字符串对象`转为 `base64` 字符串。
接收参数时 `window.atob` 将 `base64` 转为普通字符串，通过 `decode` 解码，然后在进行 `JSON.parse` 转为对象

## 使用到的方法：
`window.btoa()`
`btoa()` 方法用于创建一个 `base-64` 编码的字符串。

`window.atob()`
`atob()` 方法用于解码使用 `base-64` 编码的字符串。

`GetQueryString()` 用于获取URL参数
```js
function getQueryString(name) {
    var reg = new RegExp("(^|&)" + name + "=([^&]*)(&|$)", "i");
    var r = window.location.search.substr(1).match(reg);
    if (r != null) return decodeURI(r[2]); return null;
}
```

封装后：
```
// 生成base64
    function getObjectBase64(arg){
        return window.btoa(window.encodeURI(JSON.stringify(arg)))
    }

// 解析base64
    function parseObjectBase64(arg) {
        return JSON.parse(window.decodeURI(window.atob(arg)))
    }
```

完整版示例：
```
// a页面
    var obj = {
        a:1,
        b:{
            name:'jack',
            list:[1,2,3,4,5]
        }
    }

    let test = getObjectBase64(obj);
    window.location.href = './b.html?test=' + test


    // b页面
    let _test = parseObjectBase64(getQueryString('test'))
    console.log(JSON.parse(_test)) // 输出obj完整数据
```
