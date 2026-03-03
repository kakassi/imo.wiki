将这个单独拎出来 是因为觉得  相对需要写的长一点

首先 

__ClassTypeList  这是为了定义每个类 对应的虚表

    -- 虚表对象。

```
    local vtbl = { }
    __ClassTypeList[classType] = vtbl
    classType.__objMetatable = { 
        __index = vtbl,

    }

```