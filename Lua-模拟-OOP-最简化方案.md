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

1 
首先 cls是创建出来并且返回的

或者说 这个function最重要的功能 就是创建一个类

并且这个类 继承自 super

继承的实现方式 就是  把 super 作为 cls的 metatable的 __index

同时 cls 的 metatable的 __call 是一个function 

这个function的目的 其实是 创建一个obj

因为 创建了Class 这个类的想法 其实就是让它可以 Class()

来创建一个obj 当然 也可以用new函数来实现




