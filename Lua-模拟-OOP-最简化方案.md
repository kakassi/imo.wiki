首先记录这个方案 是因为这个是理解class 机制的基础

这个不理解 就很难理解class 

同时 这个理解成本 或者说学习成本相对比较轻松

````
function Class(super)
    local cls = {}
    cls.__index = cls
    cls.super = super

    setmetatable(cls, {
        __index = super,
        __call = function(c, ...)
            local obj = setmetatable({}, c)
            if obj.ctor then obj:ctor(...) end
            return obj
        end
    })

    return cls
end
````

使用：

````
Animal = Class()

function Animal:ctor(name)
    self.name = name
end

function Animal:speak()
    print("Animal speak")
end

Dog = Class(Animal)

function Dog:speak()
    print(self.name .. " wang!")
end

local d = Dog("Buddy")
d:speak()
````

# 1 Class 创建和返回Class
首先 cls 是创建出来并且返回的

或者说 这个function最重要的功能 就是创建一个类

并且这个类 继承自 super

继承的实现方式 就是  把 super 作为 cls的 metatable的 __index

同时 cls 的 metatable的 __call 是一个function 

这个function的目的 其实是 创建一个obj

因为 创建了Class 这个类的想法 其实就是让它可以 Class()

来创建一个obj 当然 也可以用new函数来实现


# 2 _call 创建和返回Obj

那就具体看_call 的实现 

或者说 看这两行
```
            local obj = setmetatable({}, c)
            if obj.ctor then obj:ctor(...) end
            return obj 

```

实际做的是什么呢

## 2.1 设置c 也就是cls 为这个obj的元表
同时C又是自身的 metatable的__index 所以自动就实现了继承链

这里本身似乎没啥问题 我只是有点疑惑为啥 让c直接是obj的元表 而不是 obj的metatable的 __index

gpt 给了一堆解释

除了说少了中间一个匿名表（间接表）之外 别的我是没怎么看懂的...

我感觉貌似是区别不大

先这样吧 这个可以放一放

因为我没看到功能明显的好处 或者说 我没看懂

[**请看第四条 我理解了**](https://github.com/kakassi/imo/wiki/Lua-%E6%A8%A1%E6%8B%9F-OOP-%E6%9C%80%E7%AE%80%E5%8C%96%E6%96%B9%E6%A1%88#4-%E6%88%91%E5%BF%BD%E7%84%B6%E6%84%8F%E8%AF%86%E5%88%B0%E4%BA%86%E5%A4%8D%E7%94%A8cls-%E4%BD%9C%E4%B8%BAobj%E5%85%83%E8%A1%A8%E7%9A%84%E5%A5%BD%E5%A4%84)

## 2.2 如果obj存在ctor  则自动调用ctor  

当然 现场创建的obj肯定是没有ctor的 但是我们之前创建的cls return出去之后
是可以后补 ctor的

所以这一段实际上是自动调用的obj所属类的 ctor函数 或者说 建构函数


# 3 元表链 或者说 继承链
有一点需要做一些补充说明 
那就是  cls.__index = cls

因为这里把c作为了obj的元表

所以 其实这里的 cls.__index 是为了给obj找 metatable.__index用的

如果这里没有（对应的应用层的key） 当然就要找元表的元表 也就是super 里有没有这个key

而元表的元表 也就是 __index = super,

所以说这段代码才会出现了两次 setmetatable

外层的 是为了让super成为 cls的 原表的__index

而 内层的 是为了让c成为 obj的元表 同时 cls.__index = cls 让cls自身成为obj的元表（cls）的 __index

当然了 我们可以看到 cls的元表 实际上是一个匿名的 而obj的元表 实际上是复用了 cls

# 4 我忽然意识到了复用cls 作为obj元表的好处

因为cls的数量是少的 

但是obj的数量可能是多的（相比而言）

因为根据一个class 可能会创建出来10000个obj

那么 如果这里不复用的话 那 每个obj都会有一个匿名元表

那就是大大的不划算了


1️⃣ 节省内存

只存在 一个 cls 表
所有对象共享。


2️⃣ 方法只存一份
function cls:move() end

内存里只有：

cls.move = function

10000 个对象不会复制这个函数。

这就像 C++ 的：

所有对象共享同一个 vtable


# 5 最终我们得到一个结论 那就是 lua的oop 实现 很接近于 js的 proto 原型链


prototype-based

只是proto 对应于 metatable

