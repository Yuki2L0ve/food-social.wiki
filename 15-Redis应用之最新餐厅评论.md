下面介绍最新餐厅评论这个功能的实现过程。
# 需求分析
在餐厅详情页，展示餐厅的最近十条最新评论。

# 数据库设计
```SQL
CREATE TABLE `t_reviews` (
`id`  INT(11) NOT NULL AUTO_INCREMENT ,
`fk_restaurant_id`  INT(11) NULL DEFAULT NULL COMMENT '餐厅外键ID' ,
`content`  VARCHAR(1000) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '评论内容' ,
`fk_diner_id`  INT(11) NULL DEFAULT NULL COMMENT '食客外键ID' ,
`like_it`  TINYINT(11) NULL DEFAULT NULL ,
`is_valid`  TINYINT(1) NULL DEFAULT NULL ,
`create_date`  DATETIME NULL DEFAULT NULL ,
`update_date`  DATETIME NULL DEFAULT NULL ,
PRIMARY KEY (`id`)
)
ENGINE=INNODB
DEFAULT CHARACTER SET=utf8mb4 COLLATE=utf8mb4_general_ci
AUTO_INCREMENT=1
ROW_FORMAT=COMPACT
;
```

# 解决思路
**添加餐厅评论**

![](https://camo.githubusercontent.com/8e0256f9c7336c952cb4ea91b84466e97b7ae894e6efbf81bd7d202796320cda/68747470733a2f2f696d672d626c6f672e6373646e696d672e636e2f32356431346465316563633034633633613834653761323033313530663566622e706e67237069635f63656e746572)

**数据库查询**
```SQL
select id，fk_restaurant_id， content，fk_diner_id, like_it,create_date，update_date from t_reviewswhere is_vali= 1 order by create_date desc limit 10
```

**使用Redis Lists存储**
* 添加时，将评论数据LPUSH key value保存到队列
* 查询时，利用LRANGE key 0 9 查询前10条数据

**二者对比**

从数据库中直接查询结果，简单，在数据量较小的情况下，速度应该都能接受，使用Redis保存最新数据，会提高维护成本，但随着评论数的增加，Redis查询的性能肯定会更高，速度更快，数据库压力更小。