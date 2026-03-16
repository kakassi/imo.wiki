# 1 数据结构

## Class

## classType
当我们使用 
````
function Class.Class(typeName, superType, isSingleton)
    -- 该table为类定义对应的表
    local classType = {__IsClass = true}
    ....

````

首先会创建classType 我们可以认为这个就是我们要创建的类
所以 其第一个字段 就是 __IsClass  并且是 true

typeName 是其第二个字段 自然就是记录类名

同时考察是否 在 TypeNames 里面已经记录 
````
    if TypeNames[typeName] ~= nil then
        error("The class name is used already!!!" .. typeName)
    else
        TypeNames[typeName] = classType
    end
````
还有其他字段  
_IsSingleton 是否是单例

__forceAttrRepeat 是否允许重置（属性的repeat）【这个具体实现机制和应用场景 可能需要后面再仔细看】

Component 相关
````
    -- Component列表
    classType.components = {}
    classType.componentNames = {}
    classType.method2Components = {}
````






## TypeNames 
全局类注册表
````
TypeNames = {
    ["Player"] = classType,
    ["Enemy"]  = classType,
}

````
如前面分析可以知道  这个table 实际上记载的是已经注册的类的map
或者说 映射表

### 意图

防止类名重复

方便热更新遍历所有类

提供类查询能力




# 2 数据结构的作用域
Class 是local的 但是被return出去 所以是全局的 
当然我说的这个意思 不是说 是全局变量 只是说 这个class 可以被外界所拥有 
那么  因为Class.Class 

=====

# 3 主要接口

## Class.Class

“定义一个类”的入口。

1 创建 classType
````
local classType = {__IsClass = true}

````
这个 table 代表类本身。

classType.typeName = typeName 存类名，用于调试和标识。


2 防止类名重复
````
if TypeNames[typeName] ~= nil then
    error(...)
else
    TypeNames[typeName] = classType
end

````
意图

强制：

一个类名只能注册一次

避免热更新冲突或代码错误。

单例标记
````
classType._IsSingleton = isSingleton or false

````
__forceAttrRepeat  是否允许方法覆盖


## isSubClassOf

-- 判断一个类是否是另外一个类的子类
```
function Class.isSubClassOf(cls, otherCls)
    if type(cls) ~= "table" or type(otherCls) ~= "table" then
        return false
    end
    return cls.__IsClass and otherCls.__IsClass and cls.superType and ( cls.superType == otherCls or Class.isSubClassOf(cls.superType, otherCls) )
end
```
其实我不是很喜欢这种连续的and
但是  总之 逻辑是 都得是 class 然后 cls 必须有 superType 并且 superType是 otherCls
或者 如果不是的话 则 拿着 cls.superType 递归上去 
这个逻辑还是比较简单清晰的

## isInstanceOf

````
-- 判断一个对象是否是一个类的实例（包含子类）
function Class.isInstanceOf(obj, cls)
    if type(obj) ~= "table" or type(cls) ~= "table" then
        return false
    end

    if not obj.__IsInstance or not cls.__IsClass then
        return false
    end
    local objClass = obj:getClass()
    return objClass ~= nil and (cls == objClass or Class.isSubClassOf(objClass, cls) )
end

````

这个也比较容易推断  首先两者都是table  然后  obj需是 __IsInstance  cls 需要时 _IsClass
然后 obj的class 需要是 cls 或者cls的子类

===================

我们还是来点简单的先

# LiteClass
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
LiteClass 是一个极简版继承系统 
只保留：
✅ 继承

✅ 构造函数

✅ new 创建对象

✅ 类可直接调用创建实例

##
    local cls = {__IsClass = true, __IsLiteClass = true}
    cls.typeName = typeName
    cls.className = typeName

这三行是 不用解释的

cls.__index = cls

当实例找不到字段时，就去 cls 里找。

以后实例的 metatable 会是 cls。

查找流程：

instance -> metatable(cls) -> __index -> cls


##

cls.super = superType
保存父类引用。

和完整版不同：

LiteClass 不做复杂继承缓存。

