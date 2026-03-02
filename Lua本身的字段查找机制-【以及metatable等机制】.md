理解这个 是理解 class 这个类的基础
因为如果这个不理解 不可能真正明白 class [以及component]的实现机制

============

首先 我们要知道 lua内部字段的查找流程

# 1 Lua 内部字段查找流程图（最核心）

当你写：
obj.key
Lua 内部流程是：
````
        obj.key
           │
           ▼
   rawget(obj, "key")
           │
    ┌──────┴──────┐
    │ 找到了      │ 没找到(nil)
    ▼             ▼
  直接返回      看 metatable
                    │
                    ▼
            metatable.__index ?
                    │
         ┌──────────┴──────────┐
         │                     │
     是 table              是 function
         │                     │
         ▼                     ▼
 rawget(__index, key)   __index(obj, key)

````