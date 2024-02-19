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