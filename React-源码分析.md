React 在 Github 上的地址是 [https://github.com/facebook/react/](https://github.com/facebook/react/)

源码采用模块化开发，同时使用了 TypeScript，刚接触可能会有一些困难。
## 基础的例子
先从一个基础的[例子](https://raw.githubusercontent.com/reactjs/reactjs.org/master/static/html/single-file-example.html)开始
```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```
它实现的功能是把 `<h1>Hello, world!</h1>`注入到页面中id为 `root`的元素里。这里使用了 JSX 句法，JSX是一种句法扩展，默认是不被浏览器识别的，需要借助例如 babel 的工具翻译为浏览器JS引擎能识别的句法。如下是babel解释后的语句：
```
const element = React.createElement(
  'h1',
  null,
  'Hello, world!'
);
const container = document.getElementById('root');
ReactDOM.render(element, container);
```
在这个例子中我们要关注的是 `ReactDOM.Render()` 方法是如何工作的。如下代码摘自 [`ReactDOM.js`](https://github.com/facebook/react/blob/master/packages/react-dom/src/client/ReactDOM.js):

```
const ReactDOM: Object = {
  render(
    element: React$Element<any>,
    container: DOMContainer,
    callback: ?Function,
  ) {
    return legacyRenderSubtreeIntoContainer(
      null,
      element,
      container,
      false,
      callback,
    );
  },
}

function legacyRenderSubtreeIntoContainer(
  parentComponent: ?React$Component<any, any>,
  children: ReactNodeList,
  container: DOMContainer,
  forceHydrate: boolean,
  callback: ?Function,
) {
  // TODO: Ensure all entry points contain this check
  invariant(
    isValidContainer(container),
    'Target container is not a DOM element.',
  );

  if (__DEV__) {
    topLevelUpdateWarnings(container);
  }

  // TODO: Without `any` type, Flow says "Property cannot be accessed on any
  // member of intersection type." Whyyyyyy.
  let root: Root = (container._reactRootContainer: any);
  if (!root) {
    // Initial mount
    root = container._reactRootContainer = legacyCreateRootFromDOMContainer(
      container,
      forceHydrate,
    );
    if (typeof callback === 'function') {
      const originalCallback = callback;
      callback = function() {
        const instance = DOMRenderer.getPublicRootInstance(root._internalRoot);
        originalCallback.call(instance);
      };
    }
    // Initial mount should not be batched.
    DOMRenderer.unbatchedUpdates(() => {
      if (parentComponent != null) {
        root.legacy_renderSubtreeIntoContainer(
          parentComponent,
          children,
          callback,
        );
      } else {
        root.render(children, callback);
      }
    });
  } else {
    if (typeof callback === 'function') {
      const originalCallback = callback;
      callback = function() {
        const instance = DOMRenderer.getPublicRootInstance(root._internalRoot);
        originalCallback.call(instance);
      };
    }
    // Update
    if (parentComponent != null) {
      root.legacy_renderSubtreeIntoContainer(
        parentComponent,
        children,
        callback,
      );
    } else {
      root.render(children, callback);
    }
  }
  return DOMRenderer.getPublicRootInstance(root._internalRoot);
}
```

## 一个使用了组件的例子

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