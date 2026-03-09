
---
表格对应

【P4\tools\new_data_exporter\resources】  
```
1 数值配置表 PropertyDataRogue property_data_rogue
2 肉鸽玩法表  RoguelikeData roguelike_data
3 副本难度表 RogueDifficultyData
```

=========
   startRogue(dungeonId)
   开始 

 local rogueData = RoguelikeData[dungeonId] 取数据

来源：1 RPC_CS_StartRogue 像是客户端请求的
2
3 RPC_CS_StartRandomRogue   看样子像是随机的

意外的惊喜 发现了    RoguelikeData  

也就是 数值配置表_肉鸽【RoguelikeData  】 里有 difficulty 选项  层数  floor 选项 
上面这两个很重要 

但是按照策划的说法 其实需要记得 难度 应该是 副本难度表里的 levelId 对应的 difficulty

同时需要注意 dungeon_property  对应的额 1 2 3 草 水 火
实际上就对应着 

dungeon_type 应该是 

dungeon_level 对应着 

分支嘛    副本名嘛



 local sceneId = rogueData.sceneId
  那这里有另外一个问题 副本难度表  是索引是从哪里来的 我要查一下
==
=========


主要支撑代码为两个类 RogueDungeon 和 PlayerRogueComponent

# RogueDungeon
继承：继承自 PveDungeon（PVE副本基类），表示这是一个专门用于肉鸽（Roguelike）模式的副本类。
用途：处理肉鸽场景的整体逻辑，包括战斗、buff选择、随机事件等。

服务器端实体类（Entities.SpaceEntities.SpaceClass.RogueDungeon）。


## 主要属性（Properties）：

selectNum (int, 0)：可以选择buff的数量。
               【看样子  都貌似赋值为了 Const.ROGUE_BUFF_SELECT_NUM = 1 -- 爬塔选择buff的个数】

buffIdList (IntList)：buff ID列表。


battleStartTime (int, 0)：战斗开始时间。
                 感觉这个值 对我当前做的这个单子挺重要的


battleCondition (IntBoolMap)：战斗目标完成情况。

其他内部变量如 petAttrMap、notifyMap、reRandomCount（重随机次数）、rogueData 等，用于管理随机buff、宠物属性和通知。

构造函数（ctor）：

初始化父类 PveDungeon。
设置 spaceType 为 Const.SPACE_TYPE_ROGUE_DUNGEON，表示这是一个肉鸽副本空间。
设置 clientEntityType 为 "ClientRogueDungeon"，用于客户端同步。
初始化随机buff数量 randomNum 为 Const.ROGUE_BUFF_RANDOM_NUM。
初始化内部映射表如 petAttrMap、notifyMap 等。
主要方法结构（基于文件开头和逻辑推断）：

初始化和生命周期：处理副本创建、进入/离开空间、战斗开始/结束等。
Buff管理：随机生成buff、选择buff、重随机buff等。
战斗逻辑：继承自PveDungeon的战斗机制，加上肉鸽特有的条件检查（如 battleCondition）。
事件处理：响应玩家选择、结算等。
数据同步：向客户端推送buff列表、战斗状态等。
整体架构：

职责分离：副本级别的全局管理（如所有玩家的buff池、战斗目标）。
数据流：从配置数据（如 RoguelikeData）读取关卡信息，结合随机逻辑生成内容。
扩展性：通过继承PveDungeon，支持标准PVE功能，同时添加肉鸽特有逻辑（如随机性和选择机制）。
[PlayerRogueComponent.lua](vscode-file://vscode-app/c:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/072586267e/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 的主体结构分析
类定义和继承：

类名：PlayerRogueComponent
继承：继承自 Class.Component，表示这是一个玩家组件（Player Component），用于扩展玩家实体的功能。
用途：管理单个玩家在肉鸽模式中的所有相关数据和行为，如buff、宠物、统计、奖励等。属于玩家组件（Entities.SpaceEntities.PlayerComponent.PlayerRogueComponent）。
主要属性（Properties）：

进度相关：curRogueLayer (当前挑战层)、lastRoguePassLayer (最近通关层)、curRogueLevel (当前关卡ID)、curRogueLayerState (层状态)。
Buff相关：rogueBuffs (已获得buff层数)、buffSeriesMap (流派buff统计)、rogueUltimateBuffs (必杀buff)、showBuffList (随机buff列表)。
宠物相关：roguePets (参战宠物)、selectRoguePets (备战宠物)、roguePetMap (宠物属性百分比)。
统计和奖励：rogueCombatStatistics (战斗统计)、rogueLevelBossKillCount (Boss击杀数)、rogueWeeklyBossRewardInfo (周常奖励)。
其他：rogueCombatData (战斗数据)、rogueDiceStateData (骰子状态)、rogueExchangeMap (体力兑换)等。
总计约40+个属性，覆盖肉鸽的各个方面。
构造函数（ctor）：

初始化组件特有变量，如 isShowRogueSelectUI (是否显示选择UI)、rogueRecordPlayerRealPetList (记录真实宠物列表)、roguePlayerAttrMap (玩家属性映射)。
主要方法结构（基于文件内容和逻辑推断）：

生命周期：onEnterSpace、onLeaveSpace、onClientBinded 等，处理进入/离开肉鸽空间、客户端绑定。
Buff管理：recordRogueBuff (记录buff)、checkBuffSeries (检查流派)、generateAndSendBuffSelection (生成并发送buff选择)、clientSelectRogueBuff (客户端选择buff)。
宠物管理：recordRoguePets (记录宠物)、modifyBattleFormationOnRogue (动态切换编队)、rogueTempSetPetList (临时设置宠物列表)。
统计和奖励：addRoguePass (添加通关记录)、rogueTeamDamageHp (团队伤害统计)、RPC_CS_GetRogueWeeklyKillBossReward (领取周常奖励)。
RPC方法：大量 @rpcMethod 标记的方法，如 RPC_CS_StartRogue (开始肉鸽)、RPC_CS_SelectRoguePets (选择宠物)，用于客户端-服务器通信。
其他：商店随机物品、骰子系统、兑换奖励等。
整体架构：

职责分离：专注于玩家个体数据，不涉及副本全局逻辑（那是RogueDungeon的责任）。
数据持久化：许多属性标记为 OwnClient PER 或 ServerOnly PER，表示客户端可见或服务器专用，并支持持久化。
事件驱动：通过组件方法（如 @componentMethod）响应事件，如 EVNET_OnMoneyChange (金币变化)。
扩展性：作为组件，可以轻松附加到玩家实体，支持模块化开发。大量使用配置数据（如 RoguelikeData、RandomBuffData）来驱动逻辑。
两个类的关系和对比
协作方式：RogueDungeon 管理副本环境和全局状态（如buff池），而 PlayerRogueComponent 管理每个玩家的个人状态（如已选buff）。它们通过事件和数据同步协作，例如副本生成buff后，通知玩家组件显示选择UI。
共同点：都依赖相同的配置数据（如 RoguelikeData），都处理buff、宠物、战斗统计等肉鸽核心机制。
差异：
RogueDungeon：实体类，继承自副本基类，侧重服务器端全局逻辑。
PlayerRogueComponent：组件类，附加到玩家，侧重客户端同步和个人数据管理。
代码规模：[PlayerRogueComponent.lua](vscode-file://vscode-app/c:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/072586267e/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 更长（2185行），因为它处理更多细粒度功能；[RogueDungeon.lua](vscode-file://vscode-app/c:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/072586267e/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 更简洁（790行），专注于高层逻辑。