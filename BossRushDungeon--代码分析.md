首先看看AI的分析


全息协战 【BossRush】【Boss冲刺挑战】

# 1 代码文件

BossRushDungeon （副本空间） 【继承自PveDungeon】

PlayerBossRushComponent 【玩家组件】 


```
Boss冲刺挑战系统
├── BossRushDungeon (副本空间)
│   ├── 副本状态管理 (单人/组队)
│   ├── 关卡切换与战斗流程
│   ├── 数据统计与结算
│   └── 奖励发放
└── PlayerBossRushComponent (玩家组件)
    ├── 玩家个人数据
    ├── 周期/赛季管理
    └── RPC接口处理

```

# 2 逻辑流程

## 2.1 进入副本流程
````
2.1.1 创建BossRushDungeon（支持单人和组队）
2.1.2 到准备关卡（SysConfigData.BossRushPrepareLevelId）
2.1.3 选择宠物、Buff、坦克等
2.1.4 进入Boss关卡（左/中/右三个Boss）
````
我们详细关心一下每一步做了什么 
### 2.1.1  创建BossRushDungeon（支持单人和组队）

#### 2.1.1.1 ctor 建构  

    【来自于 】  applyTeamDungeon  startSingleDungeon 等

````
    local entName = Utils.getEntNameBySceneId(dungeonSceneId)
    local dungeon = GameAPI.createEntityLocally(entName, nil, {
        sceneId = dungeonSceneId,
    })
````
   具体的流程 另外开文章描述 我们应该称之为 Dungeon模块 或者说 副本模块


#### 2.1.1.2 postInit 初始化

  分为几个部分 我个人其实觉得 这几个部分 

  本来应该分割一下函数的  
 
#####   1     根据dict参数确定副本模式（单人vs组队）

**  疑问： 1 dict是从哪里来的**

**  疑问： 2 dungeonType 和 dungeonTeamId 为什么不做成更高一层的概念 **

   **或者说  我应该回头看看 其他的副本 是不是没有 单人副本和组队副本的概念 以及 如果是组队副本 我想应该也要记下来 teamid的**
 
   leaderUid 同样存在这样的问题 除非其他副本对这个数值没有想法

   当然 看引用 可能会有一种怀疑 就是这几个数值 可能是因为 player.BILogger:customeLog 所以才产生的

   目前看很有可能了

   
   

#####   2  获取赛季周期信息（影响Boss配置、Buff选择等）
```
    -- 第2步：获取赛季和周期信息
    if Globals.globalBossRush then
        self.seasonId, self.cycleId = Globals.globalBossRush:getSeasonAndCycle()
    end
```

#####  3 加载周期配置
    -- 第3步：加载周期配置
    self.cycleConfig = BossRushCycleData[self.cycleId]  -- 从数据表查询
    -- cycleConfig包含：
    --   - bossLeft: 左Boss关卡ID
    --   - bossMid: 中Boss关卡ID
    --   - bossRight: 右Boss关卡ID
    --   - miniGameLeft: 左协助关卡ID
    --   - miniGameRight: 右协助关卡ID
    --   - specialBuffRef: 特殊Buff列表
    --   - generalBuffRef: 通用Buff列表
    --   - 等等...

    回头读完代码 可能要知道左协助关卡和右协助关卡 究竟是在干嘛

    特殊和通用buff我大概知道的   
    因为进入的时候需要选择buff



#####   4 禁用探索宠队 
   -- 第4步：禁用探索宠队
    self.forbidExplorePetTeam = true
   这个暂时不清楚 但是大概能猜到 是在选择宠物队伍的时候 不可以选择某种特殊的队伍 叫做探索宠队
   
   我猜测 应该是某种宠物队伍只能用于探索

   至于更多来龙去脉 以后再说了

##### 5 初始化三个Boss的关卡状态为"未挑战"
    ````
    -- 第5步：初始化三个Boss的关卡状态为"未挑战"
    self.levelState[self.cycleConfig["bossLeft"]] = BossRushDungeon.LevelState.BSDGS_NOPASS  -- = 0
    self.levelState[self.cycleConfig["bossMid"]] = BossRushDungeon.LevelState.BSDGS_NOPASS
    self.levelState[self.cycleConfig["bossRight"]] = BossRushDungeon.LevelState.BSDGS_NOPASS
    self.lastLevelState[self.cycleConfig["bossLeft"]] = BossRushDungeon.LevelState.BSDGS_NOPASS
    self.lastLevelState[self.cycleConfig["bossMid"]] = BossRushDungeon.LevelState.BSDGS_NOPASS
    self.lastLevelState[self.cycleConfig["bossRight"]] = BossRushDungeon.LevelState.BSDGS_NOPASS

    ````

   初始化为nopass 是可以理解的
   但是 lastLevelState 是干嘛的呢


#### 2.1.1.3 start 
````
function BossRushDungeon:start()
    BossRushDungeon.super.start(self)
    self.dungeonId = 0  -- 表示还未进入任何关卡
end
````

这个 dungeonId  是有点东西的

我先猜测一下好了 我觉得是当然所在的地图id

但是  可能是 configid 因为后面有这个一个接口 


```
function BossRushDungeon:isEnterLevel()
    return self.dungeonId == SysConfigData.BossRushPrepareLevelId
end
```

说明什么 说明这是一个 配置id

所以这两个接口 就是根据所在的 dungeonId  判断我是在入场的地方 还是 战斗的地方

```
function BossRushDungeon:isEnterLevel()
    return self.dungeonId == SysConfigData.BossRushPrepareLevelId
end

function BossRushDungeon:isBattleLevel()
    return self.dungeonId == self.cycleConfig["bossLeft"] or self.dungeonId == self.cycleConfig["bossMid"]
            or self.dungeonId == self.cycleConfig["bossRight"]
end
```

当然 还有这个判断
```
function BossRushDungeon:isBattleLeftBossLevel()
    return self.dungeonId == self.cycleConfig["bossLeft"]
end

function BossRushDungeon:isBattleRightBossLevel()
    return self.dungeonId == self.cycleConfig["bossRight"]
end

function BossRushDungeon:isBattleMidBossLevel()
    return self.dungeonId == self.cycleConfig["bossMid"]
end
```

#### 2.1.1.4 各个阶段 
    onStatusPlayerReady 
    onPlayerJoin
    onPlayerLeave
    onPlayerDeath
    onUnitJoin
    onUnitLeave
    onClientSceneLoaded




## 2.2 战斗与结算流程
```
进入关卡 → 加载Sandbox → 加Buff → 开始战斗
                                ↓
                    Boss死亡/全灭/时间到
                                ↓
            settlementLevel() 计算星级和分数
                                ↓
          updatePlayerGrades() 更新玩家数据
                                ↓
        settlementPlayer() 发放奖励
                                ↓
            返回准备关卡或离开

```

消息对应的步骤：

明确的 

RPC_CS_BossRushSetBatPetList
   选择战斗的 宠物列表


不明确的
RPC_CS_BossRushSelectTankEntId



