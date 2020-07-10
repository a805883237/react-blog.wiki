> [阮一峰·Module 的加载实现](https://es6.ruanyifeng.com/#docs/module-loader#ES6-%E6%A8%A1%E5%9D%97%E4%B8%8E-CommonJS-%E6%A8%A1%E5%9D%97%E7%9A%84%E5%B7%AE%E5%BC%82)

- CommonJS 模块输出的是一个值的拷贝，ES6 模块输出的是值的引用。
- CommonJS 模块是运行时加载，ES6 模块是编译时输出接口。

解释：
     `CommonJS` 加载的是一个**对象**（即 `module.exports` 属性），该对象只有在**脚本运行完**才会生成。而 `ES6` 模块不是对象，它的对外接口只是一种**静态定义**，在**代码静态解析阶段**就会生成。
     
### 其他的我表示不信。。自己做实验去看

***

### 自行设计实验：

##### 实验结论：
- `module.exports` 导出的 `let` 声明的**基本变量**是**可更改**的，且会**影响其他地方使用**的值。
- `export&import` 导出的 `let` 声明的**基本变量**是**不可更改**的，且会报错。
- `module.exports` 导出的函数，且通过函数修改 `module`内的变量，不会改变原来的变量值，会声明一个新的变量，且这个变量的改动会保存，在原来的基础上。（觉得很怪异）
- `export&import` 导出的函数，且通过函数修改 `export`内的变量，会**修改原来的变量**，改动**影响其他地方使用**的值。
- `export&import` 导出的** `常量`、 `变量`** 都会**影响原来的值**，且会**影响其他地方使用**。
- **引用类型** 不管哪种方式导出的，**都会修改原来的值**。


##### 实验设计思路：
    设计两个组件，两个组件分别引用通过 `commonJS(module.exports)` 、`es6(export&import)` 导出的文件，将导出的内容在组件中展示出来。
    因为 `React` 更新机制，需要使用 `订阅模式` 和 `this.forceUpdate()` 组合更新组件。（不想用 `props` 各种传递的方式）
    考虑场景的话，有以下几个：
      1. 因为 `commonJS` 是值拷贝，`const` 声明的常量没什么人会去改吧（你为啥不用变量！），所以常量部分没有考虑。
      2. `commonJS` 方式下，考虑 `let`变量、`Array`引用类型、`function 修改 局部变量`。
      3. `es6` 方式下，因为是 `静态定义`，所以考虑的场景较多， `let`,`const`,`array`,`function 修改 局部变量`。

##### 实验代码：
>> 主文件，入口文件 `index.jsx`
```js
import React, { Component } from 'react'

import ModulesAComp from './components/module_a'
import ModulesBComp from './components/module_b'
import './index.less';
class RefUseTest extends Component {
  render() {
    return (
      <div >
        <ModulesAComp />
        <ModulesBComp />
      </div>
    )
  }
}
export default RefUseTest
```

>> 用到的样式 `index.less`
```less
// 识别 JSON.stringify 产生的缩进
.format_variable_log{
    white-space: pre;
}

.pl{
    padding-left: 20px;
}
.ml{
    margin-left: 20px;
}
```

>> 组件A，用于观察、修改的组件 `components/module_a.jsx`
```js
import React, { Component } from 'react'
import { Tag, Select, Button, message } from 'antd';

import { constant_1, variable_1, constant_arr , func_change_var } from './exp/es6_exp';
import EventEmitter from '../eventEmitter'
var common_exp = require('./exp/common_exp');

const { Option, OptGroup } = Select;

class ModulesAComp extends Component {
    state = {
        value: 'common_exp_variable_1'
    }

    componentDidMount() {
        EventEmitter.on('forceUpdateChildComponent', this.handleForceUpdateOWN)
    }

    componentWillUnmount() {
        EventEmitter.on('forceUpdateChildComponent', this.handleForceUpdateOWN)
    }

    handleForceUpdateOWN = () => {
        this.forceUpdate();
    }

    handleChange = (value) => {
        this.setState({
            value
        })
    }

    changeVariableValue = () => {
        const { value } = this.state;

        try {
            switch (value) {
                case 'common_exp_variable_1': {
                    common_exp.variable_1 = common_exp.variable_1 + 1;
                    break;
                }
                case 'common_exp_constant_1': {
                    common_exp.constant_1.push('add change');
                    break;
                }
                case 'common_exp_change_common_var': {
                    common_exp.change_common_var();
                    break;
                }
                case 'es6_exp_variable_1': {
                    variable_1 = variable_1 + 1;
                    break;
                }
                case 'es6_exp_constant_1': {
                    constant_1 = constant_1 + 1;
                    break;
                }
                case 'es6_exp_func_change_var': {
                    func_change_var()
                    break;
                }
                case 'es6_exp_constant_arr': {
                    constant_arr.push('constant_arr change');
                    break;
                }
                default:
                    return;
            }
        } catch (err) {
            message.error('not change')
            return false;
        }

        EventEmitter.emit('forceUpdateChildComponent')
    }
    render() {
        const { value } = this.state;
        return (
            <div className='pl'>
                <div>
                    change common
                    <Select value={value} style={{ width: 200 }} onChange={this.handleChange}>
                        <OptGroup label="common_exp">
                            <Option value="common_exp_variable_1">variable_1</Option>
                            <Option value="common_exp_constant_1">constant_1</Option>
                            <Option value="common_exp_change_common_var">change_common_var</Option>
                        </OptGroup>
                        <OptGroup label="es6_exp">
                            <Option value="es6_exp_variable_1">variable_1</Option>
                            <Option value="es6_exp_func_change_var">variable_1 by func</Option>
                            <Option value="es6_exp_constant_1">constant_1</Option>
                            <Option value="es6_exp_constant_arr">constant_arr</Option>
                        </OptGroup>
                    </Select>
                    <Button type="primary" onClick={this.changeVariableValue}>change value</Button>
                </div>
                <p>modules A :</p>
                <div className='pl'>
                    <p>common_exp:</p>
                    <Tag color="magenta" className='format_variable_log ml'>
                        {JSON.stringify(common_exp, null, 2)}
                    </Tag>
                </div>
                <div className='pl'>
                    <p>es6_exp: </p>
                    <Tag color="lime" className='format_variable_log ml'>
                        {`\n constant_1: ${constant_1}, 
                    \n variable_1: ${variable_1}
                    \n constant_arr: ${constant_arr}`}
                    </Tag>
                </div>
            </div>
        )
    }
}
export default ModulesAComp
```

>> 组件B，用于观察、修改的组件 `components/module_b.jsx`, 和 `module_b` 相比，只有文案部分有些改动。
```js
import React, { Component } from 'react'
import { Tag, Select, Button, message } from 'antd';

import { constant_1, variable_1, constant_arr, func_change_var } from './exp/es6_exp';
import EventEmitter from '../eventEmitter'
var common_exp = require('./exp/common_exp');

const { Option, OptGroup } = Select;

class ModulesBComp extends Component {
    state = {
        value: 'common_exp_variable_1'
    }

    componentDidMount() {
        EventEmitter.on('forceUpdateChildComponent', this.handleForceUpdateOWN)
    }

    componentWillUnmount() {
        EventEmitter.on('forceUpdateChildComponent', this.handleForceUpdateOWN)
    }

    handleForceUpdateOWN = () => {
        this.forceUpdate();
    }

    handleChange = (value) => {
        this.setState({
            value
        })
    }

    changeVariableValue = () => {
        const { value } = this.state;

        try {
            switch (value) {
                case 'common_exp_variable_1': {
                    common_exp.variable_1 = common_exp.variable_1 + 1;
                    break;
                }
                case 'common_exp_constant_1': {
                    common_exp.constant_1.push('add change');
                    break;
                }
                case 'common_exp_change_common_var': {
                  common_exp.change_common_var();
                  break;
                }
                case 'es6_exp_variable_1': {
                    variable_1 = variable_1 + 1;
                    break;
                }
                case 'es6_exp_constant_1': {
                    constant_1 = constant_1 + 1;
                    break;
                }
                case 'es6_exp_func_change_var': {
                    func_change_var();
                    break;
                }
                case 'es6_exp_constant_arr': {
                    constant_arr.push('constant_arr change');
                    break;
                }
                default:
                    return;
            }
        } catch (err) {
            message.error('not change')
            return false;
        }

        EventEmitter.emit('forceUpdateChildComponent')
    }
    render() {
        const { value } = this.state;
        return (
            <div className='pl'>
                <div>
                    change common
                    <Select value={value} style={{ width: 200 }} onChange={this.handleChange}>
                        <OptGroup label="common_exp">
                            <Option value="common_exp_variable_1">variable_1</Option>
                            <Option value="common_exp_constant_1">constant_1</Option>
                            <Option value="common_exp_change_common_var">change_common_var</Option>
                        </OptGroup>
                        <OptGroup label="es6_exp">
                            <Option value="es6_exp_variable_1">variable_1</Option>
                            <Option value="es6_exp_func_change_var">variable_1 by func</Option>
                            <Option value="es6_exp_constant_1">constant_1</Option>
                            <Option value="es6_exp_constant_arr">constant_arr</Option>
                        </OptGroup>
                    </Select>
                    <Button type="primary" onClick={this.changeVariableValue}>change value</Button>
                </div>
                <p>modules B :</p>
                <div className='pl'>
                    <p>common_exp:</p>
                    <Tag color="magenta" className='format_variable_log ml'>
                        {JSON.stringify(common_exp, null, 2)}
                    </Tag>
                </div>
                <div className='pl'>
                    <p>es6_exp: </p>
                    <Tag color="lime" className='format_variable_log ml'>
                        {`\n constant_1: ${constant_1}, 
                    \n variable_1: ${variable_1}
                    \n constant_arr: ${constant_arr}`}
                    </Tag>
                </div>
            </div>
        )
    }
}
export default ModulesBComp
```

>> `commonJS`导出的内容，`components/exp/common_exp.js`
```js
let variable_1 = 'common exports variable_1 ----:'

const constant_1 = ['common', 'exports', 'constant_1'];

function change_common_var(){
    variable_1 = variable_1 + '2'
    console.log('change_common_var', variable_1)
}

module.exports = {
    variable_1,
    constant_1,
    change_common_var
}
```

>> `es6`模块导出的文件： `components/exp/es6_exp.js`
```js
export let variable_1 = 'es6 export variable_1 ----:'

export const constant_1 = 'constant_1 default ';

export const constant_arr = ['es6', 'export', 'constant_arr'];

export function func_change_var () {
    variable_1 = variable_1 + 1
}
export default constant_1;
```

> 对了，还有订阅模式文件 `EventEmitter.js`
> 此方法随便搜的 [react 中发布订阅模式使用](https://segmentfault.com/a/1190000017194450)
```js
class EventEmitter {
    constructor() {
        this.listeners = {};
    }

    on(type, cb, mode) {
        let cbs = this.listeners[type];
        if (!cbs) {
            cbs = [];
        }
        cbs.push(cb);
        this.listeners[type] = cbs;
        return () => {
            this.remove(type, cb);
        };
    }

    emit(type, ...args) {
        console.log(
            `%c event ${type} be triggered`,
            'color:rgb(20,150,250);font-size:14px',
        );
        const cbs = this.listeners[type];
        if (Array.isArray(cbs)) {
            for (let i = 0; i < cbs.length; i++) {
                const cb = cbs[i];
                if (typeof cb === 'function') {
                    cb(...args);
                }
            }
        }
    }

    remove(type, cb) {
        if (cb) {
            let cbs = this.listeners[type];
            cbs = cbs.filter(eMap => eMap.cb !== cb);
            this.listeners[type] = cbs;
        } else {
            this.listeners[type] = null;
            delete this.listeners[type];
        }
    }
}

export default new EventEmitter();
```