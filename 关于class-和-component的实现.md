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

# 3 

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


