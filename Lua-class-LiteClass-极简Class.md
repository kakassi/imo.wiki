前置文档
[Lua 模拟 OOP 最简化方案](https://github.com/kakassi/imo/wiki/Lua-%E6%A8%A1%E6%8B%9F-OOP-%E6%9C%80%E7%AE%80%E5%8C%96%E6%96%B9%E6%A1%88)


代码
````
--只实现类的继承的极简Class
function Class.LiteClass(typeName, superType)
    --return Class.LightClass(typeName, superType)
    local cls = {__IsClass = true, __IsLiteClass = true}
    cls.typeName = typeName
    cls.className = typeName
    cls.__index = cls
    cls.super = superType
    cls.getClass = function (self)
        return cls
    end
    cls.new = function(...)
        local instance = {}
        setmetatable(instance, cls)
        if instance.ctor then
            instance:ctor(...)
        end
        return instance
    end
    setmetatable(cls, {__index = superType, __call = function(self, ...)
        return cls.new(...)
    end})

    local function objGetType(self)
        return cls.typeName
    end
    cls.getClassType = objGetType
    return cls
end
````

相比于前置文档里的 实现

这个实现相对提供了 更多的功能

但是基本思路是一致的

1 设置 cls 为 obj的 元表

2 如果 obj 有ctor （或者cls 或者其 super继承链上的 class 有 ctor）
则调动ctor

3 同时把cls的__index设置为自身 其实等价于 obj的元表的__index设置为自身

4 cls的 元表的__index 设置为super 实现了继承链

5 记录了super 作为cls的一个属性

略微不同的是

1  提供了new

2 cls 元表的__call 调用了new

但是基本功能是一致的 只是多了一个new的接口而已

3 提供了 typeName  className

4 提供了 getClass 和 getClassType的方法

所以说 根本没有本质的区别 