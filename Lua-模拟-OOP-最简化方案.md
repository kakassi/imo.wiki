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

## 1 
首先 cls是创建出来并且返回的

或者说 这个function最重要的功能 就是创建一个类

并且这个类 继承自 super

继承的实现方式 就是  把 super 作为 cls的 metatable的 __index

同时 cls 的 metatable的 __call 是一个function 

这个function的目的 其实是 创建一个obj

因为 创建了Class 这个类的想法 其实就是让它可以 Class()

来创建一个obj 当然 也可以用new函数来实现


## 2

那就具体看_call 的实现 

或者说 看这两行
```
            local obj = setmetatable({}, c)
            if obj.ctor then obj:ctor(...) end
            return obj 

```

实际做的是什么呢

###1 设置c 也就是cls 为这个obj的元表
同时C又是自身的 metatable的__index 所以自动就实现了继承链

这里本身似乎没啥问题 我只是有点疑惑为啥 让c直接是obj的元表 而不是 obj的metatable的 __index

gpt 给了一堆解释

除了说少了中间一个匿名表（间接表）之外 别的我是没怎么看懂的...

我感觉貌似是区别不大

先这样吧 这个可以放一放

因为我没看到功能明显的好处 或者说 我没看懂

### 2 如果obj存在ctor  则自动调用ctor  

当然 现场创建的obj肯定是没有ctor的 但是我们之前创建的cls return出去之后
是可以后补 ctor的

所以这一段实际上是自动调用的obj所属类的 ctor函数 或者说 建构函数


