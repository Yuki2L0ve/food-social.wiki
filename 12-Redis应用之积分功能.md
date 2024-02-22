下面介绍积分功能的实现过程。
# 需求分析
* 添加积分：在上述签到的基础上添加用户积分（签到1天送10积分，连续签到2天送20积分，3天送30积分，4天以上均送50积分）
* 积分排行榜设计

# 设计思路
最简单的设计思路就是利用关系型数据库保存积分记录数据，然后进行统计，如下:
```SQL
CREATE TABLE `t_diner_points`
(   `id`            INT(11) NOT NULL AUTO_INCREMENT COMMENT '数据表主键',
`fk_diner_id` INT(11) NULL DEFAULT NULL COMMENT '用户id',
`points`         INT(11) NULL DEFAULT NULL COMMENT '积分',
`types`         INT(11) NULL DEFAULT NULL COMMENT '种类，0=签到，1=关注好友，2=添加评论 3=点赞商户',
`is_valid`    INT(11) NULL DEFAULT NULL COMMENT '是否有效',
`create_date`  DATETIME NULL DEFAULT NULL COMMENT '添加日期',
`update_date` DATETIME NULL DEFAULT NULL COMMENT '更新日期',
PRIMARY KEY (`id` )
)   ENGINE = INNODB
DEFAULT  CHARACTER SET = UTF8mb4
COLLATE = utf8mb4_general_ci
AUTO_INCREMENT = 1
ROW_FORMAT = COMPACT
;
```

这类似于一张日志表，因此数据量很大，想要统计用户积分做排行榜时，表数据可能如下：
![](https://camo.githubusercontent.com/700236495f69feb7ccf23261dbc22482f304f6fbe7cd69454f1f6aec96014065/68747470733a2f2f67697465652e636f6d2f7a68616f2d7869616f6c6f6e67312f636c6f756465696d6167652f7261772f6d61737465722f696d672f32303231303132383232303331303734392e706e67)

# 实现过程
## 添加积分
DinerController中的addPoints方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442662094-be959eb6-4fd4-4e7b-9816-03cb3b0c61d3.png)

DinerPointsService中的addPoints方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442641631-b383991e-b925-49b1-b9a4-4050e73f30ff.png)

SignService中的addPoints方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442717810-8d60139a-002d-4e85-a487-619429bc5d6a.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

SignService中的doSign方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442775858-95a0e1d2-a92b-4f8e-b22e-e40ad4d62b19.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442899540-a5cd36e8-cd8d-44e1-82a0-e908d0088027.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688442831425-1acaeef8-70af-4df2-b03d-c8c3cf113778.png)


## MySQL实现TOPN积分排行榜

获取排行榜前20的积分：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688444454721-4224c27b-0063-49fd-a8d1-1b70df792c87.png)

根据食客ID获取排行榜的积分信息：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688444795043-9fec0630-d512-4e43-8f1c-e0befc5804ac.png)

DinerPointsController中的findDinerPointRank方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688446449445-42a7a70f-55b7-4fde-8e05-f4111e381ec3.png)

DinerPointsService中的findDinerPointRank方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688446485659-9284643b-5059-4a55-b410-fd16414f7cee.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688446633701-8604a774-d1e5-459b-a9ad-96af4bad4369.png)

看上去实现简单，数据量小时运行也没大问题，但当数据量超过一定量后，就会出现很大延迟，毕竟 MySQL 查询要消耗大量 IO。
因为 t_diner_points 本质上是一张日志表，记录了所有用户的积分记录，因此直接去数据库统计的话会有如下问题：
1. SQL 编写复杂
2. 数据量大，执行统计 SQL 慢
3. 高并发下会拖累其他业务表的操作，导致系统变慢



## Redis实现TOPN积分排行榜
我们可以使用Redis中的Zset来保存用户的积分总数，因为Zset有 score 属性，能够方便保存与读取，使用指令：
```java
# 添加元素的分数，如果member不存在就会自动创建
ZINCRBY key increment member 
# 按分数从大到小进行读取
zrevrange key
# 根据分数从大到小获取member排名
zrevrank key member
```

当将用户积分记录插入数据库后，同时利用ZINCRBY指令，将数据存入 Redis，不使用ZADD是因为当用户不存在记录要插入，而且存在时需要将分数累加。
```java
 // 将积分保存到 Redis
        redisTemplate.opsForZSet().incrementScore(
                RedisKeyConstant.diner_points.getKey(), dinerId, points);
```

首先修改DinerPointsService中的addPoints方法：
![](https://cdn.nlark.com/yuque/0/2024/png/32812451/1708572598276-d771cd6f-465d-4193-a69c-b8a57e4a2173.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)


DinerPointsController中的findDinerPointRankFromRedis方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688452597702-3a54c4c8-75ea-4053-b3b0-e37026f010e8.png)

DinerPointsService中的findDinerPointRankFromRedis方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688452656305-e97ef0a8-9e19-445d-99fd-b7944db34ca2.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688452829015-fef7169d-89fd-4f27-beb7-79c1e5dd94b0.png)

分别对MySQL和Redis进行压力测试：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688453609896-e509b830-25d5-4fb3-97d6-542ba738dae3.png)

根据对比结果可知，Redis实现的性能更优。