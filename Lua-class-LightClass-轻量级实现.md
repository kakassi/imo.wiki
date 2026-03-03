代码实现

````


function Class.LightClass(typeName, superType, isSingleton)
    local classType = { __IsClass = true , __IsLightClass = true}

    -- 类型名称
    classType.typeName = typeName
 
    classType._IsSingleton = isSingleton or false

    if TypeNames[typeName] ~= nil then
        error("The class name is used already!!!" .. typeName)
    else
        TypeNames[typeName] = classType
    end

    classType.__forceAttrRepeat = {}

    -- 父类类型
    classType.superType = superType
    classType.superCachedKeys = {} -- reload之后需要清空
    classType.superNilKeys = {} -- reload之后需要清空
    -- 在Class身上记录继承关系
    classType._inheritsCount = 0
    if superType ~= nil then
        local cache = {}
        local counter = 1
        local curClass = superType
        while curClass do
            cache[counter] = curClass
            counter = counter + 1
            curClass = curClass.superType
        end
        classType._classInherits = cache
        classType._inheritsCount = counter
    end
    -- 记录类的继承关系
    if superType then
        if __InheritRelationship[superType] == nil then
            __InheritRelationship[superType] = {}
        end
        table.insert(__InheritRelationship[superType], classType)
    else
        __InheritRelationship[classType] = {}
    end

    local function objToString(self)
        if not self then
            return typeName
        end
        if not self.__instanceName then
            local str = tostring(self)
            local _, _, addr = string.find(str, "table%s*:%s*(0?[xX]?%x+)")
            self.__instanceName =  string.format("LightClass %s : %s", classType.typeName, addr)
        end

        return self.__instanceName
    end

    local function objGetClass(self)
        return classType
    end

    local function objGetType(self)
        return classType.typeName
    end
    -- 虚表对象。
    local vtbl = { }
    __ClassTypeList[classType] = vtbl
    classType.__objMetatable = { 
        __index = vtbl,
    }

    -- 对象的toString方法，输出结果为类型名称 内存地址。
    vtbl.toString = objToString

    -- 获取类
    vtbl.getClass = objGetClass

    -- 获取类型名称的方法。
    vtbl.getClassType = objGetType

    -- 直接缓存类型名称，方便调试
    vtbl.className = classType.typeName

    -- 创建对象的方法。
    classType.new = function(...)
        -- 该table为对象对应的表
        local obj = {__IsInstance = true}



        setmetatable(obj, classType.__objMetatable)

        if classType.ctor then
            classType.ctor(obj, ...)
        end

        return obj
    end


    if classType._IsSingleton then
        classType.GetInstance = function(...)
            return Class.createSingletonClass(classType, ...)
        end
    end

    classType.setSuperMeta = function()
        if superType then
            -- 有父类存在时，设置类身上的super属性
            classType.super = setmetatable( { },
            {
                __index = function(tbl, key)
                    local func = __ClassTypeList[superType][key]
                    if isCallable(func) then
                        -- 缓存查找结果
                        tbl[key] = func
                        return func
                    else
                        error("Accessing super class field are not allowed!")
                    end
                end
            } )
        end
    end

    classType.setSuperMeta()

    -- 类的metatable设置，属性写入虚表，
    setmetatable(classType,
    {
        __index = vtbl,

        __newindex = function(tbl, key, value)

            if rawget(vtbl, key) == nil or reload or ignoreDup or classType.__forceAttrRepeat[key] then
                vtbl[key] = value
                if isCallable(value) then
                    classType.superCachedKeys[key] = nil
                end
            else
                error("class " .. classType.typeName .. " has repeat attr " .. key)
            end
        end,

        -- 让类可以通过调用的方式构造。
        __call = function(self, ...)
            if classType._IsSingleton == true then 
                return Class.createSingletonClass(classType, ...)
            else
                return classType.new(...)
            end
        end
    } )

    -- 提供一个class原声vtbl的获取方法
    classType.getVtbl = function ()
        return vtbl
    end

    -- class的属性默认是不允许被重置的，添加一个允许被显示重置的方法
    -- 注意！！！ 当父类的方法被重置时，子类可能还会持有原父类方法的引用，造成替换失败，原因是vtbl缓存了父类方法，所以调用Hook方法时，请确保该方法未被调用过；否则则需要把所有子类的缓存都给清空
    classType.forceAttrRepeat = function(cls, key)
        cls.__forceAttrRepeat[key] = true 
    end
    classType.clearAttrRepeat = function(cls)
        cls.__forceAttrRepeat = {}
    end

    -- 如果有父类存在，则设置虚表的metatable，属性从父类身上取
    -- 注意，此处实现了多层父类递归调用检索的功能，因为取到的父类也是一个修改过metatable的对象。
    if superType then
        setmetatable(vtbl,
        {
            __index = function(tbl, key)
                if classType.superNilKeys[key] then
                    return nil
                end
                local ret = __ClassTypeList[superType][key]
                if ret == nil and key ~= nil then
                    classType.superNilKeys[key] = true
                elseif isCallable(ret) then
                    classType.superCachedKeys[key] = true
                    vtbl[key] = ret
                end 
                return ret
            end
        } )
    end

    return classType

end


````


和之前的LiteClass做对比的话 这个多了一些功能

比如 虚表、单例、typeNames 、属性的重复保护、__newindex 管控属性等

而 Lite已有的功能 是重合的，当然 简单点说 已有的功能其实也就是继承和创建

````

     继承就是把super设置为class的metatable的__index
     而创建就是相当于cls本身的new 需要创建出 obj 并且将obj的原表设置为 cls 并且 cls 的__index 设置为 cls自身

     当然 同时还附赠了 cls的 _call的劫持 这个实际上是为了实现cls()这个功能 或者也可以称之为语法糖 

````
# 过程分析

## 1 类对象 classType
```
local classType = { __IsClass = true , __IsLightClass = true}
classType.typeName = typeName
classType._IsSingleton = isSingleton or false


```

classType 是类对象本身

保存了类名、是否单例、继承关系等元信息

_IsSingleton 控制是否走单例构造

同时在全局 TypeNames 里注册了类名，防止重复。

````
    if TypeNames[typeName] ~= nil then
        error("The class name is used already!!!" .. typeName)
    else
        TypeNames[typeName] = classType
    end



````

## 2 _classInherits  _inheritsCount
````

    -- 父类类型
    classType.superType = superType
    classType.superCachedKeys = {} -- reload之后需要清空
    classType.superNilKeys = {} -- reload之后需要清空
    -- 在Class身上记录继承关系
    classType._inheritsCount = 0
    if superType ~= nil then
        local cache = {}
        local counter = 1
        local curClass = superType
        while curClass do
            cache[counter] = curClass
            counter = counter + 1
            curClass = curClass.superType
        end
        classType._classInherits = cache
        classType._inheritsCount = counter
    end
````
保存了 父类引用，便于方法继承

_classInherits 是按顺序的父类链

_inheritsCount 记录继承层数

还在 __InheritRelationship 全局表记录子类列表

实际的情况是 这几个属性 其实都没有真正的使用

_inheritsCount  是为了记录继承了多少层

_classInherits   是一个cache cache 对 superType for循环 或者说递归地得到了每一层 curClass

所以可以看做是一个继承链的class的快照

但是也并没有实际应用

但是调试的时候可能会比较方便

## 3 __InheritRelationship  记录类的继承关系
```
    -- 记录类的继承关系
    if superType then
        if __InheritRelationship[superType] == nil then
            __InheritRelationship[superType] = {}
        end
        table.insert(__InheritRelationship[superType], classType)
    else
        __InheritRelationship[classType] = {}
    end
```

但是也并没有实际应用

但是调试的时候可能会比较方便

## 4 objToString

获得打印字符串

````
    local function objToString(self)
        if not self then
            return typeName
        end
        if not self.__instanceName then
            local str = tostring(self)
            local _, _, addr = string.find(str, "table%s*:%s*(0?[xX]?%x+)")
            self.__instanceName =  string.format("LightClass %s : %s", classType.typeName, addr)
        end

        return self.__instanceName
    end

````

这里有一点问题不太理解

就是什么情况下会出现 self 为nil的情况

【我个人觉得 Player.toString() 这样调用的时候 会没有self】

所有带着: 访问的 那肯定都有啊

【暂时先这么理解 不继续在这个小的点上进一步扩展】

后面一段比较好解释

如果有__instanceName 会直接返回

如果没有 则需要计算


## 5 objGetClass

这个就没什么好扩展的 就是获得类定义本身

## 6 objGetType
```
    local function objGetType(self)
        return classType.typeName
    end
```

 获得类定义的字符串



## 7 虚表 
````

    -- 虚表对象。
    local vtbl = { }
    __ClassTypeList[classType] = vtbl
    classType.__objMetatable = { 
        __index = vtbl,
        -- __pairs = function(tbl) 
        --     error("pairs operation not supported for class object!")
        -- end,
        -- __ipairs = function(tbl) 
        --     error("ipairs operation not supported for class object!")
        -- end,
        -- __len = function(tbl) 
        --     error("# operation not supported for class object!")
        -- end,
    }
````

这里需要注意了 虚表是一个显著和 Lite模式不同的功能 

而且很重要 并且在实际应用中 有使用

__objMetatable 从这个取名可以看出 这个实际上是未来要给 obj作为meta表用的 

这个和lite就不同乐 lite 直接复用了 cls 但是这里没有

那就有个疑问了 如果没有复用cls 会不会内存浪费 （因为需要多个metatable ？）

答 不会 因为

classType.__objMetatable = { __index = vtbl }

setmetatable(obj, classType.__objMetatable)

所以实际上每个类值多了一张

也就是这个 classType.__objMetatable

依然是所有obj公用了一个 __objMetatable 

这个 __index 指向了 同一个vtbl

那这么做有什么好处呢？

答案是  这样是为了可热更

当然 我也只能想到这样一个好处了

因为 如果你热更的时候 cls变化了

... 这个问题明天再思考 可能需要单独开一个文章具体讨论...

！！！
todo！！！
todo
！！！！！！
todo
！！！！！！
todo
！！！
！！！


因为虚表的实现 嗯 我觉得可以单独开一个文章



## 2 单例支持

## 3 TypeNames 作为 已经注册的类名的排重

## 4 属性重复保护

 



# 附录 error pcall xpcall

error在没有被捕获的情况下
error() 会 立刻中断当前函数

会沿着调用栈向上抛出，最终终止程序

也就是说 实际上会类似于宕机

tips：

pcall = protected call → “保护调用”

xpcall = extended protected call → 支持自定义错误处理函数

意思是 受保护的调用，也就是 安全调用

保护体内的代码不会让整个 Lua 程序崩掉，而是返回状态和错误信息

示例：
````
local status, err = pcall(function()
    error("oops")
end)

print(status, err)  --> false   oops
print("program continues")  --> 会执行
````


pcall(func, arg1, arg2)  
-- 相当于 try { func(arg1,arg2) } catch(err) { return false, err }

xpcall 比 pcall 强大一点：

可以指定错误处理函数

捕获异常的同时，做自定义处理（类似 finally 或 catch）

示例

````
-- 自定义错误处理函数
local function errorHandler(err)
    print("捕获到错误：", err)
    print(debug.traceback())  -- 打印完整调用栈
end

-- 可能会出错的函数
local function riskyFunction(a, b)
    print("开始执行 riskyFunction")
    if b == 0 then
        error("除数不能为零！")  -- 抛出错误
    end
    return a / b
end

-- 使用 xpcall 调用
local status, result = xpcall(function()
    local res = riskyFunction(10, 0)
    print("计算结果:", res)
end, errorHandler)

print("status =", status)
print("程序继续执行")

````


打印
````
开始执行 riskyFunction
捕获到错误： 除数不能为零！
stack traceback:
    [C]: in function 'error'
    script.lua:8: in function 'riskyFunction'
    script.lua:15: in main chunk
status = false
程序继续执行
````