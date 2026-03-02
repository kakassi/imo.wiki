# 首先看官方定义 

`Every value in Lua can have a metatable. This metatable is an ordinary Lua table that defines the behavior of the original value under certain events. You can change several aspects of the behavior of a value by setting specific fields in its metatable. For instance, when a non-numeric value is the operand of an addition, Lua checks for a function in the field __add of the value's metatable. If it finds one, Lua calls this function to perform the addition. The key for each event in a metatable is a string with the event name prefixed by two underscores; the corresponding value is called a metavalue. For most events, the metavalue must be a function, which is then called a metamethod. In the previous example, the key is the string "__add" and the metamethod is the function that performs the addition. Unless stated otherwise, a metamethod can in fact be any callable value, which is either a function or a value with a __call metamethod. You can query the metatable of any value using the getmetatable function. Lua queries metamethods in metatables using a raw access (see rawget). You can replace the metatable of tables using the setmetatable function. You cannot change the metatable of other types from Lua code, except by using the debug library (§6.11). Tables and full userdata have individual metatables, although multiple tables and userdata can share their metatables. Values of all other types share one single metatable per type; that is, there is one single metatable for all numbers, one for all strings, etc. By default, a value has no metatable, but the string library sets a metatable for the string type (see §6.5). A detailed list of operations controlled by metatables is given next. Each event is identified by its corresponding key. By convention, all metatable keys used by Lua are composed by two underscores followed by lowercase Latin letters.`



## 1 

Every value in Lua can have a metatable. 

This metatable is an ordinary Lua table that defines the behavior of the original value under certain events.

Lua 中的每一个值都可以拥有一个元表（metatable）。

这个元表本质上是一个普通的 Lua table，用来定义该值在某些特定事件下的行为。

----
我的解释

原表本身就是一个 普普通通的 ordinary 的 table

但是这个table里定义的一些字段 实际上是一个fallback机制 或者钩子机制

去实现在一些特定情形下的特殊处理

或者说 实现一些特殊的功能

所以说 叫做 under certain events

----
## 2 

You can change several aspects of the behavior of a value by setting specific fields in its metatable.

【你可以改变这些功能(行为)  通过修改原表的一些特定的 fields】

你可以通过在元表中设置特定字段，来改变这个值在某些操作中的行为。

__add   -- 加法
__sub   -- 减法
__index -- 查找字段
__call  -- 调用


这些都是“事件钩子”。

## 3 
when a non-numeric value is the operand of an addition, Lua checks for a function in the field __add of the value's metatable.

当一个非数字值参与加法运算时，Lua 会检查该值元表中的 __add 字段。

If it finds one, Lua calls this function to perform the addition.
如果找到了，Lua 就会调用这个函数来执行加法。
```
local t = {}

setmetatable(t, {
    __add = function(a, b)
        return "你触发了加法"
    end
})

print(t + 5)

```

## 4 

The key for each event in a metatable is a string with the event name prefixed by two underscores

元表中用于定义行为的键，是以两个下划线开头的字符串。

key for each event 

key 都是一个字符串  并且这个字符串是 两个下划线开头 （underscore）  后面跟着event name


比如 
```
"__add"
"__index"
"__call"
```


the corresponding value is called a metavalue.

对应的值 就叫  metavalue


For most events, the metavalue must be a function, which is then called a metamethod.

对于大多数事件，这个值必须是一个函数，这个函数叫做：

**metamethod（元方法）**

a metamethod can in fact be any callable value

元方法实际上可以是任何可调用的值

which is either a function or a value with a __call metamethod.


也就是说：

function

或者有 __call 的值

都可以当 metamethod


可以看到 其实 方法 或者说 call 如果在特殊情况下 都会fallback的吧

