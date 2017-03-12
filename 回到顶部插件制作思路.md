Welcome to the sidebar-toolbar wiki!

这里记录一下实现这个jQuery插件的过程和思路，以后在制作jQuery插件的时候就可以照着这个思路去做。

***

### 实现功能
最开始先要实现回到顶部的功能。

主要包括三个函数：

1. move：以动画方式回到顶部

2. go：直接回到顶部

3. checkPosition：在特定位置切换回到顶部按钮的显示和隐藏

代码如下：
```
var backTop = $('#backTop'),
        Window = $(window);
    backTop.on('click', go);
    // 页面的滚动条属于document，滚动的页面其实是document，document的滚动事件冒泡被window捕获到
    Window.on('scroll', function() {
        // 滚过一屏以后出现回到顶部按钮window.innerHeigh表示浏览器视口大小
        checkPosition (window.innerHeight);
    });
    /*大部分浏览器（firefox和IE9+）滚动条位于html元素上，chrome的滚动条则位于body*/
    /*页面滚动条是属于document的，但是通过window、document.body、html（document.documentElement），可以控制它滚动到指定的位置。*/
    function move() {
        $('html, body').animate({
            scrollTop: 0
        }, 800);
    }
    // 没有动画，直接到顶部
    function go () {
        $('html, body').scrollTop(0);
    }
    function checkPosition(pos) {
        if (Window.scrollTop() > pos) {
            backTop.fadeIn().css('display', 'block');
        } else {
            backTop.fadeOut();
        }
}
```
### 用面向对象的方式将功能封装成模块
上面将几个实现功能的方法封装成了函数，不过这样的封装还很初级，利用javaScript面向对象的思想可以把这些方法封装到一个对象里，下面组合使用构造函数模式和原型模式创建一个BackTop类型对象，通过构造函数定义实例属性（给构造函数传递参数），原型定义共享的方法和属性：
```
var scrollObject = $('html, body');
    // opts是一个参数对象，用对象的方式传递参数相对参数列表更友好，因为对象会给每个参数提供一个有明确意义的标签（即属性名），而且参数的次序也变得无关紧要
    function BackTop (el, opts) {
        // jQuery.extend()方法，合并两个或多个对象到第一个对象，会遍历每个对象的属性和方法，然后合并到第一个对象，有同名的属性和方法就用后面对象的覆盖前面对象的
        this.opts = $.extend({}, BackTop.DEFAULTS, opts);
        this.$el = $(el);
        if (this.opts.mode == 'move') {
            // jquery的proxy方法相当于原生的bind方法，改变函数的执行环境，这里this原本是指向BackTop的实例(因为是调用BackTop的原型方法)，调用proxy方法后指向this.$el
            this.$el.on('click', $.proxy(this._move, this));
        } else {
            this.$el.on('click', $.proxy(this._go, this));
        }
        $(window).on('scroll', $.proxy(this._checkPosition, this));
    }
    // 随着参数逐渐增多，如果始终需要用户指定所有参数是不方便使用的，下面通过静态属性的方式添加一个默认的参数对象，当用户没有输入某个参数的时候就用默认值（在前面通过jQuery.extend()方法实现）。
    BackTop.DEFAULTS = {
        // 回到顶部的方式
        mode: 'move',
        // 回到顶部的终点
        dest: 0,
        // 表示回到顶部按钮显示隐藏切换的位置
        pos: $(window).height(),
        speed: 800
    }
    /*用字面量语法重写原型对象，减少重复代码，从视觉上更好地封装原型的功能*/
    BackTop.prototype = {
        constructor: BackTop,
        _move: function() {
            console.log('move executed~')
            var opts = this.opts,
            dest = opts.dest;
            // console.log(this)
            console.log(dest);
            if ($(window).scrollTop() != dest) {
                if (!scrollObject.is(':animated')) {
                    console.log(1);
                    console.log(scrollObject);
                    scrollObject.animate({
                        scrollTop: dest
                    }, opts.speed);
                }
            }        
        },
        _go: function() {
            var dest = this.opts.dest;
            if ($(window).scrollTop() != dest) {
               scrollObject.scrollTop(dest); 
            }       
        },
        _checkPosition: function() {
            // console.log('checkPosition executed~');
            var $el = this.$el;
            if ($(window).scrollTop() > this.opts.pos) {
                $el.fadeIn().css('display', 'block');
            } else {
                $el.fadeOut();
            }
        }
}
```
将以上代码保存为backtop.js文件，这样一来，下次要在别的地方使用回到顶部功能的时候，就不用到处复制三个函数，可以引入backtop.js作为一个模块，然后创建BackTop的实例对象即可。
### 将模块注册为jQuery插件
更进一步，这里可以将这个BackTop功能模块注册成jQuery插件，就像之前使用过的一些基于jQuery的插件一样。

这里要用到`$.fn.extend()`方法扩展jQuery.fn对象，jQuery.fn对象是jQuery.prototype的别名，使用别名是出于简洁的考虑。
```
// 将一个对象添加到jquery的原型上从而提供新的jquery实例方法，这里就相当于给jquery实例对象提供了一个backtop方法，这也是实现jquery插件的常用方法，对象里定义的方法名就是插件方法名
    $.fn.extend({
        backtop: function(opts) {
            // return 是为了实现连缀，这里的this指代调用插件时用jquery选择的元素，调用each方法是因为可能会选择多个元素，就需要隐式迭代，通过return返回jquery对象从而可以继续调用别的jquery方法，实现连缀
            // console.log(this); // 回到顶部按钮元素
            // .each()方法的回调函数的执行环境是当前dom元素，也就是说this始终指向当前dom元素，所以下面的回掉函数就是创建一个BackTop的实例，并把当前dom元素作为参数传入
            return this.each(function() {
                // 注意在这里调用的.each()方法中，this引用的是一个dom元素（当前dom元素），而创建BackTop实例后会将这个dom元素转化为一个jquery对象
                new BackTop(this, opts);
            })
        }
    })
```
***
今后的工作中，当遇到一些功能可以抽象成模块的时候，就可以沿用这个思路，如果是基于jQuery的，就可以注册成jQuery插件。
### 参考资料
1. [侧栏工具条开发-慕课网](http://www.imooc.com/learn/425)
1. javaScript高级程序设计第三版-第六章：面向对象的程序设计
1. [You Might Not Need jQuery](https://youmightnotneedjquery.com/)
1. jQuery基础教程第四版-第八章：开发插件
