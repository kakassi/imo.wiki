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










