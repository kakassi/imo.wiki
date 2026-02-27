Welcome to the imo wiki!


首先是dungeon 
 其实可能我们需要思考一个问题 就是 组件化 和 继承树 双轨情况 是不是合理


Dungeon start 从哪里调用？

首先我们要知道  EntityManager Entity

removeTimer 是 Entity的一个方法 

算了 不去再追溯了  可能会无穷无尽

====

我们首先

Entity => ServerEntity => Space => Dungeon

====
# Space
## space 有什么属性？
1 ownerPlayerId 所有者玩家ID 
2 photoWorldOwnerUid 拍照场景所有者玩家ID 这个我暂时不用管应该 但是我有点觉得其实怎么说呢 应该说 不够彻底吧 这么业务的东西放在这一层 其实有点过分了应该是


这里都有什么组件呢
ClientMsgComponent 应该是用来和客户端沟通的
SpaceSpawnComponent 应该是怪物出生点吧
SpaceTileComponent 思考一下是干嘛的


# Dungeon 
Dungeon整个类 貌似主要是实现了一个 DungeonConst.STATUS_HANDLER

或者换句话说 就是实现了一个生命周期 或者说 状态机




# BossRushDungeon
最后我们来看上层实现 或者说业务层代码


## onStatusPlayerReady
当玩家都准备好之后


## GlobalBossRush
全局的处理器 父亲是个 ServerEntity
挂在  Globals.globalBossRush 上提供便捷访问

初始化为 0
````
    self.curSeasonId = 0
    self.curCycleId = 0
    self.curCycleEndTm = 0
    self.nextCycleBegTm = 0
    self.nextCycleEndTm = 0
````
但是很快会调用 start

至于 start是从哪里调用出来的 我不得而知
经过 logstack 可以知道 是从 [关于游戏的启动](https://github.com/kakassi/imo/wiki/%E5%85%B3%E4%BA%8E%E6%B8%B8%E6%88%8F%E7%9A%84%E5%90%AF%E5%8A%A8)中来


GlobalBossRush 是一个 ServerEntity 所以会自动弹出 start

并且 可以调用entity上的 addRepeatTimer


---

实际每秒中回调的 方法 
_updateSeasonCycleTimerHandler

所做的事情 是 根据当前时间 刷新 周期 和赛季id 以及结束id 
并记载下一个周期的起始时间和结束时间

-- 当然 很明显 这个是为了同步客户端

而且 根据他们的说法 这个其实会被

function PlayerBossRushComponent:heartbeat1s() 所 刷新
````
-- 1s定时器
---@componentMethod
function PlayerBossRushComponent:heartbeat1s()
    if Globals.globalBossRush == nil then
        return
    end

    local bossRushSeasonId, bossRushCycleId = Globals.globalBossRush:getSeasonAndCycle()
    if bossRushSeasonId == nil or bossRushCycleId == nil then
       return 
    end

    if self.curBossRushCycleId ~= bossRushCycleId then
        self.lastBossRushCycleId = self.curBossRushCycleId
        self.curBossRushCycleId = bossRushCycleId
        self:onBossRushCycleChange()
    end

    if self.lastBossRushCycleId == 0 then
        self.lastBossRushCycleId = 1
    end

    if self.curBossRushSeasonId ~= bossRushSeasonId then
        self.curBossRushSeasonId = bossRushSeasonId
        self:onBossRushSeasonChange()
    end

    if self.curBossRushCycleId > 0 and self.curBossRushCycleEndTm ~= Globals.globalBossRush.curCycleEndTm then
        self.curBossRushCycleEndTm = Globals.globalBossRush.curCycleEndTm
    end

    if self.curBossRushCycleId == 0 and self.nextBossRushCycleBegTm ~= Globals.globalBossRush.nextCycleBegTm then
        self.nextBossRushCycleBegTm = Globals.globalBossRush.nextCycleBegTm
        self.nextBossRushCycleEndTm = Globals.globalBossRush.nextCycleEndTm
    end
end
````


## PlayerBossRushComponent
所谓的全息协战的 玩家身上的数据
### 需要落地的数据 
1 curBossRushSeasonId 当前赛季id
2 curBossRushCycleId 当前周期id




### 不需要落地的数据
1 curBossRushCycleEndTm

````
    if self.curBossRushCycleId > 0 and self.curBossRushCycleEndTm ~= Globals.globalBossRush.curCycleEndTm then
        self.curBossRushCycleEndTm = Globals.globalBossRush.curCycleEndTm
    end
````

  这段为啥是从 global读取 global又是从哪里读取 之后再说吧 


### heartbeat1s

这个上面已经说了 是为了刷新数值
但是这样就有一个问题 

这个数值同步给客户端是如何自动同步的？
【当然是底层自动去同步 脏了就同步 至于底层怎么做到的...暂时我就不管了吧】

当然也可以问问就是了


猛然看到了utils 有了 6605 行了 这可以说真的很让人震惊了


=============











