下面介绍好友功能是实现过程。
# 需求分析
好友功能是目前社交场景的必备功能之一，一般好友相关的功能包含有：关注/取关、我（他)）的关注、我（他)的粉丝、共同关注、我关注的人也关注他等这样一些功能。
# 表结构设计
```SQL
DROP TABLE IF EXISTS `t_follow`;
CREATE TABLE `t_follow`  (
  `id` INT(11) NOT NULL AUTO_INCREMENT, 
  `diner_id` INT(11) NULL DEFAULT NULL,        #'用户外键'
  `follow_diner_id` INT(11) NULL DEFAULT NULL, #'用户食客外键'
  `is_valid` TINYINT(1) NULL DEFAULT NULL,
  `create_date` DATETIME(0) NULL DEFAULT NULL,
  `update_date` DATETIME(0) NULL DEFAULT NULL,
  PRIMARY KEY (`id`) USING BTREE,
  INDEX `index_followeddiner_valid`(`follow_diner_id`, `is_valid`) USING BTREE
) ENGINE = INNODB CHARACTER SET = utf8 COLLATE = utf8_general_ci ROW_FORMAT = DYNAMIC;
```

在表t_follow中有一个字段is_valid，这个字段其实很重要：
* 当is_valid=1，表示目前处于关注状态
* 当is_valid=0，表述目前处于取关状态

# 实现过程
下图阐述了关注/取关的业务逻辑：

![](https://camo.githubusercontent.com/2e8733716b4c9b3b160d810b515d33d9f6a6cddc16c2aa573708d88be43ff0fe/68747470733a2f2f696d672d626c6f672e6373646e696d672e636e2f65323763656433666232653834643465626237623831626562666366343835632e706e67237069635f63656e746572)

在上图中有个变量isFollowed，它也是很重要的，它表示是否关注：
* 如果isFollowed=1，表示想要关注
* 如果isFollowed=0，表示不想关注


关注/取关的follow方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353826762-53b93947-971b-4aca-a16b-e42ae5861261.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

根据上图，对应到代码中就有三种实现逻辑：
1. 如果`follow == null && isFollowed == 1`，就表示从来没有关注过他，现在要关注他  --> 添加关注
2. 如果`follow != null && follow.getIsValid() == 1 && isFollowed == 0`，就表示关注过他，且目前处于关注状态，然后要进行取关他  --> 取关
3. 如果`follow != null && follow.getIsValid() == 0 && isFollowed == 1`，就表示曾经关注过他，且目前处于取关状态，然后又要重新关注他  -> 重新关注

添加关注列表到redis中的addToRedisSet方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688352137717-588acb85-17d0-4bee-8c9b-8d88717cc55b.png)

从redis中移除关注列表的removeFromRedisSet方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688352183085-9faaf9b8-383e-468e-9c09-27bca3c9f7fd.png)

关注的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353353232-f0795441-7f39-4f62-b918-fe3f1599a722.png)

取关的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353935194-1e7b63f6-41ce-48b7-9d44-5928ff427169.png)

查询共同关注列表：
* 从Redis中读取登录用户的关注列表与查看用户的关注列表，然后进行交集操作，获取共同关注的用户id
* 然后通过食客服务传入用户id数据获取用户基本信息
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688358176727-6800ec84-98b9-46d2-8fb4-5928644a07ce.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

共同关注的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688358395167-c3180d8a-2324-414e-9918-6b7d1707115a.png)

查看粉丝列表：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688364496527-08f788ce-4a35-4eee-9aa5-51e083c6efa3.png)

粉丝列表的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688364554612-687c42c7-e54b-477a-825b-564531ff7c5a.png)