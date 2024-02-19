下面是关于抢购代金券的内容。

# 总体概述
**需求说明**
* 设置抢购活动，比如活动对应的代金券、开始时间、结束时间、秒杀卷的数量等
* 定时开始抢购活动，禁止超卖
* 用户抢购限制，一个用户只能购买一单

**表结构设计**

代金券表：
```SQL
CREATE TABLE `t_vouchers` (
`id`  int(10) NOT NULL AUTO_INCREMENT , 
`title`  varchar(255),											--代金券标题
`thumbnail`  varchar(255),									--缩略图
`amount`  int(11)  ,												--抵扣金额
`price`  decimal(10,2) ,										--售价
`status`  int(10) ,												  ---1=过期 0=下架 1=上架
`start_use_time`  datetime NULL,						--开始使用时间
`expire_time` datetime NULL NULL,						--过期时间
`redeem_restaurant_id` int(10),             --验证餐厅
`stock`  int(11) NULL DEFAULT ,							--库存
`stock_left` int(11),								      	--剩余数量
`description`  varchar(255),								--描述信息
`clause`  varchar(255),                     --使用条款
  `create_date`  datetime NULL DEFAULT NULL , --创建时间
  `update_date`  datetime NULL DEFAULT NULL , --更新时间
`is_valid`  tinyint(1) NULL DEFAULT NULL ,  --是否有效
 PRIMARY KEY (`id`)
)
```
抢购活动表：
```SQL
CREATE TABLE `t_seckill_vouchers` (
`id`  int(11) NOT NULL AUTO_INCREMENT ,   
`fk_voucher_id`  int(11) NULL DEFAULT NULL ,  --关联的餐厅ID
`amount`  int(11) NULL DEFAULT NULL ,				  --代金券的数量
`start_time`  datetime NULL DEFAULT NULL ,    --活动开始时间
`end_time`  datetime NULL DEFAULT NULL ,		  --活动结束时间
`is_valid`  int(11) NULL DEFAULT NULL ,				--是否有效
`create_date`  datetime NULL DEFAULT NULL ,	  --创建时间
`update_date`  datetime NULL DEFAULT NULL ,	  --更新时间
PRIMARY KEY (`id`)
)
```
订单表：
```SQL
CREATE TABLE `t_voucher_orders` (
`id`  int(11) NOT NULL AUTO_INCREMENT ,
`order_no`  varchar(255)  ,        --订单编号
`fk_voucher_id` int(11)  ,				--关联的餐厅ID
`fk_diner_id`  int(11)  ,					--关联的食客ID
`qrcode`  varchar(255) ,					--图片地址
`payment`  tinyint(4) ,						--支付方式：0=微信支付 1=支付宝支付
`status`  tinyint(1) ,						--订单状态：-1=已取消 0=未支付 1=已支付 2=已消费 3=已过期
`fk_seckill_id`  int(11) , 				--如果是抢购订单时，抢购订单的id
`order_type`  int(11),						--订单类型：0=正常订单 1=抢购订单
`create_date`  datetime,					--创建时间
`update_date`  datetime ,					--更新时间
`is_valid`  int(11) NULL DEFAULT NULL , --是否有效
PRIMARY KEY (`id`)
)
```

**添加代金券的逻辑流程：**
1. 非空校验
2. 验证数据库中是否已经存在该券的秒杀活动
3. 插入数据库

**抢购代金券的逻辑流程：**
1. 非空校验
2. 基本参数校验
3. 判断此代金券是否加入抢购
4. 判断是否有效
5. 判断是否开始、结束
6. 判断是否卖完
7. 判断登陆用户信息
8. 判断登陆用户是否抢到（一个用户针对这次活动只能买一次）
9. 扣库存
10. 下单

**压力测试步骤：**
1. 多人抢购代金券：模拟5000个并发，2000个账号进行抢购100张代金券。出现了超卖，数据库中代金券数量为负数；
2. 模拟某个用户多次抢购：模拟10000个并发，一个账号进行抢购。结果后台会报错，同时订单表会针对一个 voucher 一个用户多个订单。

Redis防止超卖
解决思路：
* 将抢购活动写入 Redis 中，通过 Redis 自减指令扣除库存。
* 使用了 Hash 数据类型，key为：代金券的key + 代金券ID， value为：代金券数量
压力测试：
* 再次出现了超卖和一个用户多个订单；
分析原因：
* Redis 这里实际上是一个查询库存，再扣除库存的操作，这是一个两步操作，并发场景下会出现问题，我们只需要两个操作在同一个线程中执行即可，也就是保证它的原子性。
解决：采用Lua脚本
* 在减库存时，使用的 lua 脚本操作了 Redis，因为减库存时，我们需要判断系统库存够不够，然后才能减掉，这里是两个操作，如果分开独立执行，那么可能出现错误（因为客户端是多线程），因此我们采用 lua 脚本将两步操作放到一起同时在 Redis 中执行（Redis是单线程操作，故不会出现安全问题）
压力测试：
* 超卖解决掉了但是依旧会出现一个用户多个订单；
Redis 限制一人一单
* 采用 Redis 分布式锁来限制用户
抢购代金券具体逻辑：
1. 非空校验
2. 基本参数校验
3. 判断此代金券是否加入抢购
4. 判断是否有效
5. 判断是否开始、结束
6. 判断是否卖完
7. 判断登陆用户信息
8. 判断登陆用户是否抢到（一个用户针对这次活动只能买一次）
9. 加锁：
● String lockName = lock + dinerInfo.getId() + ":" + voucherId; // 使用 Redis 锁一个账号只能购买一次
● bool lockKey = redisLock.tryLock(lockName, expireTime);   //expireTime 超时时间
10. 判断lockKey是否为true，为true意味着拿到锁了，执行下单
11. 下单
12. 扣库存
13. 解锁
● redisLock.unlock(lockName);