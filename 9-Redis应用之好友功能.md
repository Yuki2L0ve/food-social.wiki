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
# 实现过程
下图阐述了关注/取关的业务逻辑：

![](https://camo.githubusercontent.com/2e8733716b4c9b3b160d810b515d33d9f6a6cddc16c2aa573708d88be43ff0fe/68747470733a2f2f696d672d626c6f672e6373646e696d672e636e2f65323763656433666232653834643465626237623831626562666366343835632e706e67237069635f63656e746572)

关注/取关的follow方法：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353826762-53b93947-971b-4aca-a16b-e42ae5861261.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

添加关注列表到redis中的addToRedisSet方法：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688352137717-588acb85-17d0-4bee-8c9b-8d88717cc55b.png)

从redis中移除关注列表的removeFromRedisSet方法：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688352183085-9faaf9b8-383e-468e-9c09-27bca3c9f7fd.png)

关注的运行效果：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353353232-f0795441-7f39-4f62-b918-fe3f1599a722.png)

取关的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688353935194-1e7b63f6-41ce-48b7-9d44-5928ff427169.png)

查询共同关注列表：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688358176727-6800ec84-98b9-46d2-8fb4-5928644a07ce.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

共同关注的运行效果：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688358395167-c3180d8a-2324-414e-9918-6b7d1707115a.png)

查看粉丝列表：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688364496527-08f788ce-4a35-4eee-9aa5-51e083c6efa3.png)

粉丝列表的运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688364554612-687c42c7-e54b-477a-825b-564531ff7c5a.png)