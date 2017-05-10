最近在公司做首页改版，刚好把这个侧栏工具条应用上了，应用的过程中发现两个问题，这里记录一下

***
### IE8/9中console object
测试的时候发现回到顶部功能在IE8/9中失效，在其它主流浏览器中都能起作用，更怪异的是在IE8/9中打开开发者工具时功能又生效了，根据这个现象我感觉插件本身没有bug，是对IE8/9的兼容出了问题。
Google之，在stackoverflow上找到了答案，`console object`在IE8/9中只有打开开发者工具才能支持，所以要兼容IE8/9就要删除或者注释掉console语句，果然我把js里的console语句都注释掉之后就解决了这个bug，只能说IE8/9的这个特性真的很奇葩……
### 滚动监听事件要注意优化减少DOM操作
在公司首页改版里，有很多DOM操作是滚动事件里通过判断元素位置触发，一开始只是简单实现了功能，没有考虑性能，后来发现整个页面做出来以后滚动起来有点卡顿感，感觉到可能是DOM操作需要优化。
其实优化的思路很简单：DOM操作都是在两种状态下切换，可以给切换的DOM元素定义一个变量表示它的状态（比如：显示/隐藏，固定/不固定等），然后通过`if`语句判断状态变量的`true` or `false`来决定切换状态的DOM操作代码是否执行。
具体到这个侧栏工具条的插件里，回到顶部按钮通过checkPosition函数判断位置执行切换，可以用上面的思路进一步改进：
首先在`BackTop`构造函数里添加一个属性`isShow`来表示回到顶部按钮的显示状态（这里也可以在backtop模块函数里定义一个isShow变量）：
```
function BackTop (el, opts) {
        // body...
        this.opts = $.extend({}, BackTop.DEFAULTS, opts);
        this.$el = $(el);
        this.isShow = false; // 表示按钮是否显示的状态变量，默认是不显示，所以初始为false
        if (this.opts.mode == 'move') {
            // jquery的proxy方法相当于原生的bind方法，改变函数的执行环境，这里this原本是指向BackTop的实例(因为是调用BackTop的原型方法)，调用proxy方法后指向this.$el
            this.$el.on('click', $.proxy(this._move, this));
        } else {
            this.$el.on('click', $.proxy(this._go, this));
        }
        $(window).on('scroll', $.proxy(this._checkPosition, this));
        // this._checkPositionOnload();
        this._checkPosition();
}
```
然后简单修改一下`checkPosition`函数：
```
_checkPosition: function() {
            // console.log('checkPosition executed~');
            var $el = this.$el;
            if ($(window).scrollTop() > this.opts.pos) {
                if (!this.isShow) {
                    $el.fadeIn().css('display', 'block');
                    this.isShow = true;
                }
                
            } else {
                if (this.isShow) {
                    $el.fadeOut();
                    this.isShow = false;
                }
                
            }
}
```
通过判断isShow属性的布尔值来决定是否执行按钮显示隐藏的切换。

这里的思想其实是在尽可能地避免不必要的DOM操作，在交互效果的开发中，牢记这一思想能很好地提升性能和页面的流畅度。

## 参考资料
1. [为什么IE 的Javascript仅在打开开发人员工具时工作？](http://ask.helplib.com/45476)
1. [Debounce jquery scroll events-stackoverflow](http://stackoverflow.com/questions/36415992/debounce-jquery-scroll-events)