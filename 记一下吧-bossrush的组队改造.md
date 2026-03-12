1 settlementGame 
```
        -- todo 这个和队长就有了相关性了 
        if d:isTeamDungeon() then
            if player.id == d.leaderEid then
``` 
 这个地方和队长有关系

2 


3

其实想想 如果换了队长 把这个leaderEid  也同步换了 是不是就好了



================

这个单子其实分几个点
1 我们如何搞环境
因为客户端经常 你懂的 各种各样的问题 所以有一些现在需要直接服务器指令
比如 


1) 获得玩家 


进入副本 或者说 点击开始挑战
p50:RPC_CS_BossRushGotoGuanka(1016301)


### 1 RPC_CS_BossRushGotoGuanka 开始挑战

转到了 space 或者说 
BossRushDungeon:onPlayerReqGotoGuanka

参数 player guankaid  reason
ps 感觉这里嘛 reason是不可能有reason的

首先肯定要有player
而且player必须要有space
这都没问题

checkCanGoGuanka检查是不是可以进
参数 guankaid  
     player

首先guankaData cycleData

然后一大段是为了 check 是否是队伍 如果是队伍  则这个player必须是队长

或者...  为啥这里用or呢 不是有一个就可以了嘛  这个可以事后看看

然后就是要检查队员状态

但是如果允许换队长的话 这里的问题就来了

其实检查了两件事  

就是是否准备好 是否有宠物

其实我觉得 这里不应该以来是不是队长了

或者说 构造teamerInfo的时候 不应该以来是不是队长了

因为队长可能会换 

所以应该是检查的时候 如果是队长 就跳过去

如果不是队长 才检查是不是准备好

当然 宠物本身也至少有要一个
你不能完全没有宠物

但是奇怪 如果不是teamdungeon  为啥不检查宠物数量？ 我不理解 哦 可能会检查身上难道？？？？

还是说无论如何都会检查？

还有一个检查 就是 如果是中央 boss 则要保证 前两个关卡的状态都是pass的 有一个不pass 就不行















其他接口
### 1 RPC_CS_BossRushSetBatPetList
设置对应关卡的宠物列表
参数： levelId
       petIdLsit

首先 petIdLsit 首先记在玩家身上
``` 
        self.bossRushLevelPetPrepareList[levelId] = petIdLsit
```
    key 为关卡id 

然后调用 updatePlayerSelectPetList
   是刷新某个玩家  对某个关卡...
   所以 玩家一定要有 
   如果levelId 没有的话 则认为是要全量刷新 
   在玩家join in的时候调用
   如果levelId 有 则是定点刷新
   比如的 就是我某个玩家对着某个副本进行设置

 具体一点就是 首先 要有teaminfo
  需要注意 ...


由此可以知道  开始战斗的时候 必然会要检查是否都准备好了 我们可以check一下




  




其实 首先要看
1 leaderEid 有没有变过 其实这里是不是需要leaderEid 我觉得也难讲 既然都有uid 为啥还需要eid
2 

function TeamComponent:isDungeonTeamLeader()
    return self.dungeonTeamInfo and self.uid == self.dungeonTeamInfo.leaderUid
end
 是不是leader 其实这个的判断是合理的吧 应该 而且我认为交换了队长的话 其实被小环的那个 应该也是要同步改变的 
but 我忽然觉得那边貌似没有同步改变。。。




         if not player:isDungeonTeamLeader() or player.id ~= self.leaderEid then
            return NoticeDef.ERROR_BOSSRUSH_NOT_TEANLEADER
        end