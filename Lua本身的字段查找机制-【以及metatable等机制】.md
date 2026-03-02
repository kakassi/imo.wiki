理解【Lua 字段查找机制】 是理解 class 这个类的基础

因为如果不理解【Lua 字段查找机制】 不可能真正明白 **class [以及component]**的实现机制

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

我们简单点说，metatable 可以认为是一种fallback机制

或者说默认机制

或者直接地说 如果我在table里找不到某一个字段

比如key

那么就会去这个table的 metatable里去找__index

也就是说 ，metatable的 __index 是字段本身的fallback

再进一步 如果这个__index 是table 则说明 fallback 是用  数据的方式 提供 了 fallback

而 如果 __index 是一个function 则意味着 它是以 函数的机制 进行fallback

并且在第一种情况下 

也就是 metatable.__index 是table的情况下 如果也没有对应的key

则会去找这个metatable.__index 的 metatable.__index

所以说这是一个继承链的机制


