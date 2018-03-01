React 在 Github 上的地址是 [https://github.com/facebook/react/](https://github.com/facebook/react/)

源码采用模块化开发，同时使用了 TypeScript，刚接触可能会有一些困难。

先从一个基础的[例子](https://raw.githubusercontent.com/reactjs/reactjs.org/master/static/html/single-file-example.html)开始
```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```


这是一个使用了组件的例子

```
var React = require('react');
var ReactDOM = require('react-dom');

class MyComponent extends React.Component {
  render() {
    return <div>Hello World</div>;
  }
}

ReactDOM.render(<MyComponent />, node);
```
我们的类 `MyComponent` 继承自 `React.Component`，它实现了一个 `render()` 方法。

如下是 `React.js` 的代码片段：
```
import {Component, PureComponent} from './ReactBaseClasses';

const React = {
  Component,
}
export default React;
```
我们可以知道`Component`是在 `ReactBaseClasses`中定义的。如下代码摘自 `ReactBaseClasses.js`:
```
function Component(props, context, updater) {
  this.props = props;
  this.context = context;
  this.refs = emptyObject;
  // We initialize the default updater but the real one gets injected by the
  // renderer.
  this.updater = updater || ReactNoopUpdateQueue;
}
Component.prototype.isReactComponent = {};
Component.prototype.setState = function(partialState, callback) {
}
Component.prototype.forceUpdate = function(callback) {
  this.updater.enqueueForceUpdate(this, callback, 'forceUpdate');
};
export {Component, PureComponent};
```