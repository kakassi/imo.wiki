理解【Lua 字段查找机制】 是理解 class 这个类的基础

因为如果不理解【Lua 字段查找机制】 不可能真正明白 **class [以及component]**的实现机制

============

首先 我们要知道 lua内部字段的查找流程

# 1 Lua 内部字段查找流程图 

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


# 2 Lua 写入流程 

首先我们要知道  

对LuaVm 来说  根据是左值还是右值

读取和写入 会对应着两条指令GETTABLE 和 SETTABLE 指令

GETTABLE   运行时的逻辑

```
rawget(obj, "a")
    │
    ├── 有 → 返回
    └── 没有 → 看 metatable.__index

```

写入时
obj.a = 10

编译后的字节码

SETTABLE R0 "a" R1    【把 R1 的值写入 R0 的 key="a"】

```
rawget(obj, "a")
    │
    ├── 有 → rawset(obj, "a", value)
    └── 没有 → 看 metatable.__newindex
```

所以 前者触发  __index

后者处罚 __newindex

简单地说 就是 读取不存在的话 触发元表里的 __index 钩子
而写入不存在（写入一个新的值） 触发 __newindex 钩子

具体如下：



所以我们可以知道 其实 metatable 有 __index 是正常的 因为读取一般总是需要fallback的 
而有__newindex 并非一定 因为

如果存在元表 metatable 且存在 metatable.__newindex

那么写入一个新值的时候 会直接
1 如果是个function 调这个方法
2 如果是个table 则直接在这个 table上 rawset
第一个情况当然我可以在原表上调用 rawset
```
setmetatable(obj, {
    __newindex = function(t, key, value)
        print("拦截写入:", key, value)
        rawset(t, key, value)
    end
})

```

而第二个情况
```
local proxy = {}

setmetatable(obj, {
    __newindex = proxy
})
```

就会变成直接写到 proxy里去

````
rawget(obj,"a") → nil
    ↓
rawset(proxy, "a", 10)
````

应该说 这个跟我们大部分情况下的直观感受是不一致的



# 3 rawget / rawset

1️⃣ rawget

忽略 metatable，直接查表本身。

2️⃣ rawset

忽略 __newindex，直接写入。


=========================================

# 4 实现私有变量
Lua 没有真正 private，但可以用闭包实现。

````
local private = setmetatable({}, {__mode = "k"})

function Class()
    local cls = {}
    cls.__index = cls

    setmetatable(cls, {
        __call = function(c, ...)
            local obj = setmetatable({}, c)
            private[obj] = {}
            if obj.ctor then obj:ctor(...) end
            return obj
        end
    })

    return cls
end
````

应用层代码
````
Person = Class()

function Person:ctor(name)
    private[self].name = name
end

function Person:getName()
    return private[self].name
end

local p = Person("Tom")
print(p:getName())
print(p.name) -- nil（访问不到）
 

````
为什么这样能私有？
private[obj]

只能在当前文件访问。

外部代码没有 private 表的引用。

但是调用到 getName 则可以..


# 5  总结一下
````
setmetatable    元表

__index         查找失败的 fallback

__newindex      写入拦截

rawget         生get 跳过 __index

rawset         生写入 跳过 __newindex

metatable 链   实现继承

闭包 + 弱表     实现私有变量

````

需要注意的是 最后一条 弱表 的概念意义 和原因 
意图

涉及到gc相关  我们需要另外起一个文章专门描述