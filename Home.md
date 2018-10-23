# 2018

## 2018-10

> 2018-10-08

- `z-index` 被 `transform` 影响无法跳出父元素的问题

## 2018-09

> 2018-09-29

- `-webkit-box-orient: vertical;` webpack 编译自动移除的问题

```bash
# autoprefixer 会帮你删除老式过时的代码
# autoprefixer 也会帮你增加新前缀

# 去除自动移除功能
autoprefixer({ remove: false })

# 去除自动增加新前缀功能
autoprefixer({ add: false })
```

> 2018-09-17

- `apply` 数组参数，`call` 正常参数，`bind` 绑定不执行函数，正常参数，可以改变显示传参顺序

```js
function f() {
  console.log("参数", arguments);
}

f.apply(null, [1, 2, 3]); // 参数 { '0': 1, '1': 2, '2': 3 }
f.call(null, 1, 2, 3); // 参数 { '0': 1, '1': 2, '2': 3 }
f = f.bind(null, 1, 2, 3);
f(); // 参数 { '0': 1, '1': 2, '2': 3 }
f(4, 5, 6); // 参数 { '0': 1, '1': 2, '2': 3, '3': 4, '4': 5, '5': 6 }
```

## 2018-03

> 2018-03-08

浏览器缓存分为强缓存和协商缓存。当客户端请求某个资源时，获取缓存的流程如下

```bash
先根据这个资源的一些 http header 判断它是否命中强缓存，如果命中，则直接从本地获取缓存资源，不会发请求到服务器；

当强缓存没有命中时，客户端会发送请求到服务器，服务器通过另一些 request header验证这个资源是否命中协商缓存，称为 http再验证，如果命中，服务器将请求返回，但不返回资源，而是告诉客户端直接从缓存中获取，客户端收到返回后就会从缓存中获取资源；

强缓存和协商缓存共同之处在于，如果命中缓存，服务器都不会返回资源；

区别是，强缓存不对发送请求到服务器，但协商缓存会。

当协商缓存也没命中时，服务器就会将资源发送回客户端。

当 ctrl+f5 强制刷新网页时，直接从服务器加载，跳过强缓存和协商缓存；

当 f5 刷新网页时，跳过强缓存，但是会检查协商缓存；
```

- 强缓存

```bash
Expires（该字段是 http1.0 时的规范，值为一个绝对时间的 GMT 格式的时间字符串，代表缓存资源的过期时间）

Cache-Control:max-age（该字段是 http1.1 的规范，强缓存利用其 max-age 值来判断缓存资源的最大生命周期，它的值单位为秒）
```

- 协商缓存

```bash
Last-Modified（值为资源最后更新时间，随服务器response返回）

If-Modified-Since（通过比较两个时间来判断资源在两次请求期间是否有过修改，如果没有修改，则命中协商缓存）

ETag（表示资源内容的唯一标识，随服务器response返回）

If-None-Match（服务器通过比较请求头部的If-None-Match与当前资源的ETag是否一致来判断资源是否在两次请求之间有过修改，如果没有修改，则命中协商缓存）
```

> 2018-03-07

`JavaScript`避免浏览器`Reflow`(重排)

- `style`样式修改

```js
const dom = document.getElementById('id');

// Bad 引发多次 Repaint(重绘)
dom.style.color = '#f00';
dom.style.fontSize = '22px';
...

// Good 或者直接使用 class
dom.style = Object({}, dom.style, {color: '#f00', fontSize: '22px'});
```

- 避免频繁操作`DOM`

```js
const dom = document.getElementById("id");

// Bad
[1, 2, 3].forEach(item => {
  dom.innerHTML += `<div>${item}</div>`;
});

// Good
let _html = "";
[1, 2, 3].forEach(item => {
  _html += `<div>${item}</div>`;
});
dom.innerHTML = _html;
```

- 先为元素设置`display: none`，操作结束后再把它显示出来，因为在`display`属性为`none`的元素上进行的`DOM`操作不会引发`回流`和`重绘`。

- 对具有复杂动画的元素使用绝对定位，使它脱离文档流，否则会引起父元素及后续元素频繁回流。

## 2018-02

> 2018-02-07

`replace`实现字符串首字母大写

```js
// 大写每个单词的首字母

const arr = ["abc", "laili", "hello"];

const res = arr.map(item =>
  item.replace(/^\w/g, (a, b, c) => {
    // a 0 abc
    // l 0 laili
    // h 0 hello
    console.log(a, b, c);
    return a.toLocaleUpperCase();
  })
);

console.log(res); // [ 'Abc', 'Laili', 'Hello' ]
```

> 2018-02-05

`dataset`取值浏览器兼容

1. `chrome firefox` 表现一致
2. 设置值`data-set`形式，取值`dataSet`形式

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>data-set</title>
</head>

<body>
  <div>测试dataset取值方式浏览器兼容性</div>
  <div>待测试</div>
  <div id="origin1" data-nick-name="nick-name">
    <ul>
      <li>
        data-nick-name="nick-name"
      </li>
    </ul>
  </div>
  <div id="origin2" data-nickName="nickName">
    <ul>
      <li>
        data-nickName="nickName"
      </li>
    </ul>
  </div>
  <div>data-set结果</div>
  <ul>
    <li>
      <div id="result1"></div>
    </li>
  </ul>
  <div>dataSet结果</div>
  <ul>
    <li>
      <div id="result2"></div>
    </li>
  </ul>
  <script>
  var origin1 = document.getElementById('origin1'),
    origin2 = document.getElementById('origin2'),
    result1 = document.getElementById('result1'),
    result2 = document.getElementById('result2');

  result1.innerText = origin1.dataset['nick-name'] + ' , ' + origin1.dataset['nickName'];
  // chrome 版本 63.0.3239.84（正式版本） （64 位）
  // undefined , nick-name
  // firefox 58.0.1 (64 位)
  // undefined , nick-name
  // ie11 版本：11.483.15063.0
  // nick-name , nick-name
  result2.innerText = origin2.dataset['nick-name'] + ' , ' + origin2.dataset['nickName'];
  // chrome
  // undefined , undefined
  // firefox
  // undefined , undefined
  // ie11
  // undefined , undefined

  </script>
</body>

</html>
```

![dataset属性浏览器支持情况g](http://ofnrozs7q.bkt.clouddn.com/18-2-5/17538290.jpg)

> 2018-02-02

递归

```js
// 递归实现
function fibonacci(n) {
  if (n <= 1) return 1;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(222));

// 尾调用优化
function tailFibonacci(n, act1, act2) {
  act1 = act1 || 1;
  act2 = act2 || 1;
  if (n <= 1) return act2;
  return tailFibonacci(n - 1, act2, act1 + act2);
}

console.log(tailFibonacci(222));
```

margin 塌陷（margin 重叠）

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>margin塌陷</title>
  <style>
  * {
    margin: 0;
    margin: 0;
  }

  body {
    background-color: #cedede;
  }

  .box {
    /*办法一*/
    /*overflow: hidden;*/
    /*办法二，会有边框*/
    /*border: 1px solid transparent;*/
    /*方法三*/
    font-size: 0;

    background-color: #fcb;
  }

  .item {
    /*方法三*/
    display: inline-block;
    width: 100px;
    height: 100px;
    margin-top: 100px;
    background-color: #a985a2;
  }

  </style>
</head>

<body>
</body>
<div class="box">
  <div class="item"></div>
</div>

</html>
```

## 2018-01

> 2018-01-11

`React`组件嵌套问题

```bash
# 页面 /demo.js
<Layout>
  <div>...</div>
</Layout>

# 布局文件 /layout.js
# 使用class方式
export default class Layout extends Component {
  render(){
    return (
      <div style={{ display: 'flex', userSelect: 'none' }}>
        <Navigation />
        {this.props.children}
      </div>
    );
  }
}

# 函数方式
const Layout = ({ children }) => (
  <div style={{ display: 'flex', userSelect: 'none' }}>
    <Navigation />
    {children}
  </div>
)

export default Layout;
```
