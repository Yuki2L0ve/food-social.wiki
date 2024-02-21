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
7. 判断登录用户信息
8. 判断登录用户是否抢到（一个用户针对这次活动只能买一次）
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
7. 判断登录用户信息
8. 判断登录用户是否抢到（一个用户针对这次活动只能买一次）
9. 加锁：
* String lockName = lock + dinerInfo.getId() + ":" + voucherId; // 使用 Redis 锁一个账号只能购买一次
* bool lockKey = redisLock.tryLock(lockName, expireTime);   //expireTime 超时时间
10. 判断lockKey是否为true，为true意味着拿到锁了，执行下单
11. 下单
12. 扣库存
13. 解锁：redisLock.unlock(lockName);

# 基础环境配置
为了更好地进行压力测试，需要重新运行一个新的t_diners的SQL数据库表，表内有2005个用户，方便模拟高并发抢票。

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031033626-be416a3b-efc3-448d-ab0b-b8923331cdad.png)

下载并安装JMeter压力测试软件，进入bin目录，可以点击ApacheJMeter.jar 或者 jmeter.bat 即可启动JMeter工具。
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031149847-39ce1f0e-1aa4-4a55-a3e3-dc67824a1fc1.png)

为了防止输出中文乱码，在bin目录中找到jmeter.properties文件，然后修改成sampleresult.default.encoding=UTF-8即可。
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031790825-c8f0b236-41b1-4ff0-839e-75699ea0b9e8.png)

按照如下操作设置成中文：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031263492-76965c5c-68bf-421e-a4ab-645f8e20052c.png)

打开线程组.jmx文件：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031442812-dba79f8f-160e-4a6b-88a9-15ba1c121672.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031421110-4a5c3260-9125-4287-a8a4-51a859b988aa.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031465214-8ba4d723-c67c-43b8-8d8b-2c498bdcf32e.png)

在ms-oauth2-server项目的test测试目录下编写OAuth2ServerApplicationTests.java：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031991279-8d5a0fdf-859a-4476-8863-03312907a211.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688031931431-40165dcb-fef4-46cc-8f3b-3bd8b4b560d9.png)

然后创建OAuthControllerTest生成token，文件存在ms-oauth-server这个项目的根目录下：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688032271340-5c12eb08-c465-4354-a2c8-611d9203a14d.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688032254618-080520bd-cbec-4d91-98a8-e9c19601e77b.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

执行writeToken方法，在根目录下生成了tokens.txt文件，里面是生成了2000个token：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688032646012-e158ed5d-20f7-436c-bb80-27969132730d.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

然后刷新redis，可以看到生成了2000个token：

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688032704204-3a6a6800-3640-4064-8491-6d419c029332.png)

使用postman测试一下生成的token是否可以用：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688032898216-c1636292-e958-4b5a-9379-7a7fc59f3297.png)


# 使用数据库实现带来的两个问题
添加秒杀活动
```java
/**
* 添加需要抢购的代金券   即商家发布抢购活动（抢购活动是由商家发布的，跟用户没有关系）
* @param seckillVouchers
*/
@Transactional(rollbackFor = Exception.class)
public void addSeckillVouchers(SeckillVouchers seckillVouchers) {
   // 非空校验
   AssertUtil.isTrue(seckillVouchers.getFkVoucherId() == null, "请选择需要抢购的代金券");
   AssertUtil.isTrue(seckillVouchers.getAmount() == 0, "请输入抢购总数量");
   Date now = new Date();
   AssertUtil.isNotNull(seckillVouchers.getStartTime(), "请输入开始时间");
   // 生产环境下面一行代码需放行，这里注释方便测试
   // AssertUtil.isTrue(now.after(seckillVouchers.getStartTime()), "开始时间不能早于当前时间");
   AssertUtil.isNotNull(seckillVouchers.getEndTime(), "请输入结束时间");
   AssertUtil.isTrue(now.after(seckillVouchers.getEndTime()), "结束时间不能早于当前时间");
   AssertUtil.isTrue(seckillVouchers.getStartTime().after(seckillVouchers.getEndTime()), "开始时间不能晚于结束时间");

   // 验证数据库中是否已经存在该券的秒杀活动
   SeckillVouchers seckillVouchersFromDb = seckillVouchersMapper.selectVoucher(seckillVouchers.getFkVoucherId());
   AssertUtil.isTrue(seckillVouchersFromDb != null, "该券已经拥有了抢购活动");
   // 插入数据库
   seckillVouchersMapper.save(seckillVouchers);
}
```

客户端秒杀
```java
/** 原始的走关系型数据库的流程
* 抢购代金券   即客户开始秒杀抢购代金券
*
* @param voucherId   代金券 ID
* @param accessToken 登录token
* @Para path 访问路径
*/
@Transactional(rollbackFor = Exception.class)
public ResultInfo doSeckill(Integer voucherId, String accessToken, String path) {
   // 基本参数校验
   AssertUtil.isTrue(voucherId == null || voucherId < 0, "请选择需要抢购的代金券");
   AssertUtil.isNotEmpty(accessToken, "请登录");

   // 判断此代金券是否加入抢购
   SeckillVouchers seckillVouchers = seckillVouchersMapper.selectVoucher(voucherId);
   AssertUtil.isTrue(seckillVouchers == null, "该代金券并未有抢购活动");;
   // 判断是否有效
   AssertUtil.isTrue(seckillVouchers.getIsValid() == 0, "该活动已结束");
   // 判断是否开始、结束
   Date now = new Date();
   AssertUtil.isTrue(now.before(seckillVouchers.getStartTime()), "该抢购还未开始");
   AssertUtil.isTrue(now.after(seckillVouchers.getEndTime()), "该抢购已结束");
   // 判断是否卖完
   AssertUtil.isTrue(seckillVouchers.getAmount() < 1, "该券已经卖完啦");
   // 获取登录用户信息
   String url = oauthServerName + "user/me?access_token={accessToken}";
   ResultInfo resultInfo = restTemplate.getForObject(url, ResultInfo.class, accessToken);
   if (resultInfo.getCode() != ApiConstant.SUCCESS_CODE) {
       resultInfo.setPath(path);
       return resultInfo;
   }

   // 这里的data是一个LinkedHashMap，SignInDinerInfo
   SignInDinerInfo dinerInfo = BeanUtil.fillBeanWithMap((LinkedHashMap) resultInfo.getData(), new SignInDinerInfo(), false);
   // 判断登录用户是否已抢到(一个用户针对这次活动只能买一次)
   VoucherOrders order = voucherOrdersMapper.findDinerOrder(dinerInfo.getId(), seckillVouchers.getFkVoucherId());
   AssertUtil.isTrue(order != null, "该用户已抢到该代金券，无需再抢");

   // 扣库存
   int count = seckillVouchersMapper.stockDecrease(seckillVouchers.getId());
   AssertUtil.isTrue(count == 0, "该券已经卖完啦");

   // 下单
   VoucherOrders voucherOrders = new VoucherOrders();
   voucherOrders.setFkDinerId(dinerInfo.getId());
   voucherOrders.setFkSeckillId(seckillVouchers.getId());
   voucherOrders.setFkVoucherId(seckillVouchers.getFkVoucherId());
   String orderNo = IdUtil.getSnowflake(1, 1).nextIdStr();
   voucherOrders.setOrderNo(orderNo);
   voucherOrders.setOrderType(1);
   voucherOrders.setStatus(0);
   count = voucherOrdersMapper.save(voucherOrders);
   AssertUtil.isTrue(count == 0, "用户抢购失败");

   return ResultInfoUtil.buildSuccess(path, "抢购成功");
}
```

针对数据库实现，进下来准备进行压力测试，不过我们先来看一下t_seckill_vouchers这个表，针对id=1这条数据，其代金券的主键fk_voucher_id=1，我们针对fk_voucher_id=1发起一个抢购秒杀活动：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688033109043-ef32fabc-b33f-41e3-8176-06dcbf718098.png)
数量amount=100，按照正常逻辑，抢购秒杀完后，会在t_voucher_order这个订单表中生成100条数据。

进行“**多人测试抢购代金券**”：
模拟5000个线程并发，2000个用户抢购这100张代金券：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688044695693-1308ad81-4afb-4e9e-b686-a7f503f10586.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688044759118-ddfe4ea6-65f9-489f-ae7b-5bdb781b136e.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688044784869-e179c0a4-4675-4351-8388-d7435f9c09fa.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688044825775-0afc1aa4-3527-4190-b084-9688a0bacb96.png)
发现amount变成了-9，这说明出现了超卖。


进行“某个用户发起多个抢购请求”：

模拟一个用户发起抢购请求，看看他一个人能不能抢购多张代金券（正常情况下是一个人只能抢购一张代金券）：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688045344536-7dc2e12f-307c-41f7-9114-a36033ed942c.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

经过使用数据库实现，我们发现会出现两个问题：
1. 当多个用户并发抢购代金券时，会出现库存超卖变为负数问题；（超卖问题）
2. 当一个用户抢购代金券时，他竟然能一个人抢购多张代金券；（一人一单问题）

# 解决超卖问题
接下来使用Redis来解决问题。
对于addSeckillVouchers方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688305982166-662cba3f-65e7-414a-ad10-2a9c9e24456d.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)
此时我们是将抢购活动插入到Redis中了， 而不是插入到MySQL数据库中：
![](https://cdn.nlark.com/yuque/0/2024/png/32812451/1708505381580-30daf55f-4826-4590-9b9e-3c0c8e4b33e5.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

对于doSeckill方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688305893101-a13ce3d7-976d-472c-922a-79c7d6ae27d8.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)
此时我们进行了两处修改：
* 将“从数据库中查询抢购活动”修改为“从Redis中查询抢购活动”；
* 将“从数据库中扣减库存”修改为“从Redis中扣减库存”；
![](https://cdn.nlark.com/yuque/0/2024/png/32812451/1708505937407-56785cc1-d54f-44f9-8796-ba93dcdffcc7.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

在JMeter中进行“**多人测试抢购代金券**”：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688305350781-1facf7ea-a2db-4b10-a92a-f4201f25267b.png)
为什么会是这样呢？我们来分析原因：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688305447250-e6d4835d-6b1b-4c09-a915-43bc2ac6338f.png)
如果count<0，则会抛出"该券已经卖完啦"异常，然后程序就中断了，就不会再继续往下执行了。即当超过100条数据时，此时count<0，那么后面的下单逻辑就不再执行，那么mysql中t_vouchers_orders这个订单表就不会再生成数据，因此mysql中t_vouchers_orders表中就只会有100条数据。因此这也就是为什么我们看到在Redis中出现库存变为了负数，但是在MYSQL中却仍然能生成正确的100条订单而不是超过100条订单（因为某一时刻Redis出现超卖了，那么就会抛出全局异常处理，使得后面的下单操作不能继续执行）。

**那如果我们把Redis扣减库存操作放到下单操作后面会怎么样呢？这样能否解决Redis多扣库存的问题呢？**

这其实是不行的，这样就会导致redis中amount仍然小于0，即库存仍然多扣，并且mysql中t_voucher_orders订单表中不再是100条数据，而是超过100条。这就造成"多扣库存"和"订单超卖"。

至于为什么redis中amout这个库存量会是负数，这是因为高并发场景下，在某个时刻有多个线程执行扣库存操作，在判断count < 0的时候并不是同时的，因此就会出现误认为count仍然是>=0的情况，那么就会导致amount多减。

如果我们把扣库存放到下单的后面，并且加上事务，这样可以解决mysql中t_vouchers_orders订单表中是100条数据，但是仍然不能解决 redis中amount<0库存多扣问题。（这是因为Redis在扣减库存时抛出了该券已经卖完啦的全局异常，由于有事务的异常回滚处理，所以订单是符合逻辑的，但是Redis却还在扣减库存呢。）
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688306674874-924e170d-9deb-4ef9-9d5a-6861517abb36.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688306714840-de9726ca-df8c-4878-948e-c9180bbd1b30.png)

**我们有没有办法可以解决多人抢购时，保证redis中库存量amount不多扣呢？**

为什么amount会被多扣呢？因为我们是先去redis中查库存，然后再执行扣库存。也就是说有查库存和扣库存这两个操作。那么在高并发场景下，执行这两个操作就会出现问题。
解决方法：
* 让查库存和扣库存这两种操作在同一个线程中完成，保证原子性。

这可以使用Lua脚本来完成！
在减库存时，使用的Lua脚本操作了Redis，因为减库存时，我们需要先判断系统库存够不够，然后才能减掉库存，这里其实是两个操作，如果分开独立执行，那么有可能会出现错误（因为客户端是多线程)，因此我们采用Lua脚本将两步操作放到一起同时在Redis中执行(Redis是单线程操作，故不会出现安全问题)。

编写stock.lua脚本：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688308816316-3cdc9ac0-657a-46e4-84c7-636f7a84fff0.png)
修改doSeckill方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688308741068-94caabc7-77e6-4cdd-a61a-19e8a37e266d.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)
使用Lua脚本：
![](https://cdn.nlark.com/yuque/0/2024/png/32812451/1708507745454-edd2d062-bfba-45bd-9e8a-cdeadd23e0b3.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)
运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688308872934-4388332e-18d6-4bd9-a9e6-8aa388e404d4.png)

可以看到，此时解决了库存量amount超卖问题，并且MYSQL中表t_voucher_orders订单数是正确的。

# 解决一人一单问题
在上面的做法中，我们已经解决了"多人抢购代金券"问题，即解决了超卖问题。但是"某个用户多次抢购代金券"问题仍然没有得到解决，即还未解决一人一单问题。
这可以使用 手写redis分布式锁 或者 直接使用Redisson实现分布式锁。
## 锁的产生
锁是一种保护机制，在多线程的情况下，保证数据操作的一致性。
## 分布式锁的实现
方法有三种：
* 基于数据库实现；
* 基于Zookeeper实现；
* 基于Redis实现；

在本项目中是基于Redis实现的分布式锁。
## 分布式锁的条件
实现分布式锁需要满足三点：
1. 多进程可见；
2. 互斥；
3. 可重入；

**多进程可见**

Redis本身就是基于JVM之外的，因此满足多进程可见的要求。

**互斥**

同一时间只能有一个进程获取锁标记，我们可以通过redis的setnx实现，只有第一次执行的才会成功并返回1，其它情况返回0。setnx key value将key设置值为value，如果key不存在，这种情况下等同SET命令。当key存在时，什么也不做。SETNX是”SET if Not eXists”的简写。
```java
# 第一次设置lock，成功返回1
192.168.65.3:2>setnx test abc
"1"
# 如果存在，再次设置会返回0
192.168.65.3:2>setnx test 123
"0"
192.168.65.3:2>del test
"1"
192.168.65.3:2>setnx test 123
"1"
```

解决死锁：

但是使用setnx命令设置锁会出现死锁情况，比如当get lock以后出现了异常以后并没有将锁删除，而且这把锁也没有过期时间，因此其他请求就再也获取不到这把锁了，这就是死锁。于是，后来Redis对 set 指令进行了改进，可以添加过期时间。当然有人会使用expire 指令将key进行过期，但这样就不能保证setnx和expire 的原子操作了。
```java
SET KEY VALUE EX [seconds] PX [milliseconds] NX XX

# EX seconds -设置键key的过期时间，单位时秒
# PX milliseconds -设置键key的过期时间，单位时毫秒
# NX - 只有键不在的时候才会设置key的值
# XX - 只有键key存在的时候才会设置key的值
```
set lock 123 EX 60 NX是原子操作，因此如果使用最简单的Redis分布式锁的话就可以使用set指令。
代码如下：
```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.params.SetParams;

public class RedisLock {

    private static final String LOCK_SUCCESS = "OK";
    private static final long UNLOCK_SUCCESS = 1L;

    /**
     * 尝试获取分布式锁
     *
     * @param jedis      Redis客户端
     * @param lockKey    锁
     * @param value      锁的值
     * @param expireTime 超期时间
     * @return 是否获取成功
     */
    public static boolean tryLock(Jedis jedis, String lockKey,
                                  String value, int expireTime) {
        // 自旋锁
        while (true) {
            // set key value ex seconds nx(只有键不存在的时候才会设置key)
            String result = jedis.set(lockKey, value,
                    SetParams.setParams().ex(expireTime).nx());
            if (LOCK_SUCCESS.equals(result)) {
                return true;
            }
        }
    }

    /**
     * 释放分布式锁
     *
     * @param jedis   Redis客户端
     * @param lockKey 锁
     * @return 是否释放成功
     */
    public static boolean unlock(Jedis jedis, String lockKey) {
        Long result = jedis.del(lockKey);
        if (UNLOCK_SUCCESS == result) {
            return true;
        }
        return false;
    }

}
```

## 可重入锁
重入锁，指的是以线程为单位，当一个线程获取对象锁之后，这个线程可以再次获取本对象上的锁，而其他的线程是不可以的。可重入锁的意义在于防止死锁。
实现原理是通过为每个锁关联一个请求计数器和一个占有它的线程。当计数为0时，认为锁是未被占有的;线程请求一个未被占有的锁时，JVM将记录锁的占有者，并且将请求计数器置为1。
如果同一个线程再次请求这个锁，计数将递增;每次占用线程退出同步块，计数器值将递减。直到计数器为0,锁被释放。
关于父类和子类的锁的重入：子类覆写了父类的synchonized方法，然后调用父类中的方法，此时如果没有重入的锁，那么这段代码将产生死锁。
```java
/**
 * 为每个锁关联一个请求计数器和一个占有它的线程。
 * 当计数为0时，认为锁是未被占有的；
 * 线程请求一个未被占有的锁时，JVM将记录锁的占有者，并且将请求计数器置为1 。
 */
public class ReentrantLock {

    boolean isLocked = false;
    Thread lockBy = null; // 独占线程
    int lockedCount = 0; // 计数器

    public synchronized void lock() throws InterruptedException {
        Thread thread = Thread.currentThread();
        while (isLocked && lockBy != thread) { // 判断加锁，而且线程不是当前线程
            wait();
        }
        isLocked = true;
        lockedCount++; // 计数器 +1
        lockBy = thread;

    }

    public synchronized void unlock() {
        if (Thread.currentThread() == this.lockBy) { // 判断是否是当前线程
            lockedCount--;
            if (lockedCount == 0) {  // 计数器为0时，释放锁
                isLocked = false;
                notify();
            }
        }
    }

}
```

## Redis设计可重入锁
**设计思路**
```java
假设锁的key为” lock "，hashKey是当前线程的id: " threadId "，锁自动释放时间假设为20
获取锁的步骤:
	1、判断lock是否存在 EXISTS lock
		2、不存在，则自己获取锁，记录重入层数为1.
		2、存在，说明有人获取锁了，下面判断是不是自己的锁，即判断当前线程id作为hashKey是否存在:HEXISTS lock
	threadId
		3、不存在，说明锁已经有了，且不是自己获取的，锁获取失败.
		3、存在，说明是自己获取的锁，重入次数+1: HINCRBY lock threadId 1 ，最后更新锁自动释放时间，EXPIRE
lock 20

释放锁的步骤:
		1、判断当前线程id作为hashKey是否存在:HEXISTS lock threadId
			2、不存在，说明锁已经失效，不用管了
			2、存在，说明锁还在，重入次数减1:HINCRBY lock threadId -1 ，
				3、获取新的重入次数，判断重入次数是否为0，为8说明锁全部释放，删除key: DEL lock
```
因此，存储在锁中的信息就必须包含：key、线程标识、重入次数。不能再使用简单的key-value结构，这里推荐使用hash结构。而且要让所有指令都在同一个线程中操作，那么使用lua脚本。

**设计 lock.lua 脚本**
```java
local key = KEYS[1]; -- 第1个参数,锁的key
local threadId = ARGV[1]; -- 第2个参数,线程唯一标识
local releaseTime = ARGV[2]; -- 第3个参数,锁的自动释放时间

if(redis.call('exists', key) == 0) then -- 判断锁是否已存在
    redis.call('hset', key, threadId, '1'); -- 不存在, 则获取锁
    redis.call('expire', key, releaseTime); -- 设置有效期
    return 1; -- 返回结果
end;

if(redis.call('hexists', key, threadId) == 1) then -- 锁已经存在，判断threadId是否是自己    
    redis.call('hincrby', key, threadId, '1'); -- 如果是自己，则重入次数+1
    redis.call('expire', key, releaseTime); -- 设置有效期
    return 1; -- 返回结果
end;
return 0; -- 代码走到这里,说明获取锁的不是自己，获取锁失败
```

**设计 unlock.lua 脚本**
```java
local key = KEYS[1]; -- 第1个参数,锁的key
local threadId = ARGV[1]; -- 第2个参数,线程唯一标识

if (redis.call('HEXISTS', key, threadId) == 0) then -- 判断当前锁是否还是被自己持有
    return nil; -- 如果已经不是自己，则直接返回
end;
local count = redis.call('HINCRBY', key, threadId, -1); -- 是自己的锁，则重入次数-1

if (count == 0) then -- 判断是否重入次数是否已经为0
    redis.call('DEL', key); -- 等于0说明可以释放锁，直接删除
    return nil;    
end;
```

## 手写分布式锁
**编写 RedisLock 类**
```java
@Getter
@Setter
public class RedisLock {

    private RedisTemplate redisTemplate;
    private DefaultRedisScript<Long> lockScript;
    private DefaultRedisScript<Object> unlockScript;

    public RedisLock(RedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
        // 加载释放锁的脚本
        this.lockScript = new DefaultRedisScript<>();
        this.lockScript.setScriptSource(new ResourceScriptSource(new ClassPathResource("lock.lua")));
        this.lockScript.setResultType(Long.class);
        // 加载释放锁的脚本
        this.unlockScript = new DefaultRedisScript<>();
        this.unlockScript.setScriptSource(new ResourceScriptSource(new ClassPathResource("unlock.lua")));
    }

    /**
     * 获取锁
     * @param lockName 锁名称
     * @param releaseTime 超时时间(单位:秒)
     * @return key 解锁标识
     */
    public String tryLock(String lockName, long releaseTime) {
        // 存入的线程信息的前缀，防止与其它JVM中线程信息冲突
        String key = UUID.randomUUID().toString();

        // 执行脚本
        Long result = (Long)redisTemplate.execute(
                lockScript,
                Collections.singletonList(lockName),
                key + Thread.currentThread().getId(), releaseTime);

        // 判断结果
        if(result != null && result.intValue() == 1) {
            return key;
        }else {
            return null;
        }
    }
    /**
     * 释放锁
     * @param lockName 锁名称
     * @param key 解锁标识
     */
    public void unlock(String lockName, String key) {
        // 执行脚本
        redisTemplate.execute(
                unlockScript,
                Collections.singletonList(lockName),
                key + Thread.currentThread().getId(), null);
    }
}
```

**初始化Bean**
```java
@Configuration
public class RedisLockConfiguration {

    @Resource
    private RedisTemplate redisTemplate;

    @Bean
    public RedisLock redisLock() {
        RedisLock redisLock = new RedisLock(redisTemplate);
        return redisLock;
    }
}
```

**分析业务修改 Mapper 和 Service**
Mapper
```java
// 根据食客 ID 和代金券 ID 及订单状态查询代金券订单
@Select("select id, order_no, fk_voucher_id, fk_diner_id, qrcode, payment," +
        " status, fk_seckill_id, order_type, create_date, update_date, " +
        " is_valid from t_voucher_orders where fk_diner_id = #{dinerId} " +
        " and fk_voucher_id = #{voucherId} and is_valid = 1 and status between 0 and 1 ")
VoucherOrders findDinerOrder(@Param("dinerId") Integer dinerId,
                             @Param("voucherId") Integer voucherId);
```
Service
```java
// 判断登录用户是否已抢到(一个用户针对这次活动只能买一次)
VoucherOrders order = voucherOrdersMapper.findDinerOrder(dinerInfo.getId(),
                                                         seckillVouchers.getFkVoucherId());
AssertUtil.isTrue(order != null, "该用户已抢到该代金券，无需再抢");
```

**修改 SeckillService 中的秒杀业务**
```java
@Resource
private RedisLock redisLock;

/**
 * 抢购代金券
 *
 * @param voucherId   代金券 ID
 * @param accessToken 登录token
 * @Para path 访问路径
 */
@Transactional(rollbackFor = Exception.class)
public ResultInfo doSeckill(Integer voucherId, String accessToken, String path) {
    // 基本参数校验
    AssertUtil.isTrue(voucherId == null || voucherId < 0, "请选择需要抢购的代金券");
    AssertUtil.isNotEmpty(accessToken, "请登录");

    // ----------注释原始的走 关系型数据库 的流程----------
    // 判断此代金券是否加入抢购
    // SeckillVouchers seckillVouchers = seckillVouchersMapper.selectVoucher(voucherId);
    // AssertUtil.isTrue(seckillVouchers == null, "该代金券并未有抢购活动");

    // ----------采用 Redis 解问题----------
    String redisKey = RedisKeyConstant.seckill_vouchers.getKey() + voucherId;
    Map<String, Object> seckillVoucherMaps = redisTemplate.opsForHash().entries(redisKey);
    SeckillVouchers seckillVouchers = BeanUtil.mapToBean(seckillVoucherMaps, SeckillVouchers.class, true, null);

    // 判断是否有效
    AssertUtil.isTrue(seckillVouchers.getIsValid() == 0, "该活动已结束");
    // 判断是否开始、结束
    Date now = new Date();
    AssertUtil.isTrue(now.before(seckillVouchers.getStartTime()), "该抢购还未开始");
    AssertUtil.isTrue(now.after(seckillVouchers.getEndTime()), "该抢购已结束");

    // 判断是否卖完通过 Lua 脚本扣库存时判断
    //AssertUtil.isTrue(seckillVouchers.getAmount() < 1, "该券已经卖完了");

    // 获取登录用户信息
    String url = oauthServerName + "user/me?access_token={accessToken}";
    ResultInfo resultInfo = restTemplate.getForObject(url, ResultInfo.class, accessToken);
    if (resultInfo.getCode() != ApiConstant.SUCCESS_CODE) {
        resultInfo.setPath(path);
        return resultInfo;
    }
    // 这里的data是一个LinkedHashMap，SignInDinerInfo
    SignInDinerInfo dinerInfo = BeanUtil.fillBeanWithMap((LinkedHashMap) resultInfo.getData(),
            new SignInDinerInfo(), false);
    // 判断登录用户是否已抢到(一个用户针对这次活动只能买一次)
    VoucherOrders order = voucherOrdersMapper.findDinerOrder(dinerInfo.getId(),
            seckillVouchers.getFkVoucherId());
    AssertUtil.isTrue(order != null, "该用户已抢到该代金券，无需再抢");

    // ----------注释原始的走 关系型数据库 的流程----------
    // 扣库存
    // int count = seckillVouchersMapper.stockDecrease(seckillVouchers.getId());
    // AssertUtil.isTrue(count == 0, "该券已经卖完了");

    // 使用 Redis 锁一个账号只能购买一次
    String lockName = RedisKeyConstant.lock_key.getKey() + dinerInfo.getId() + ":" + voucherId;
    // 加锁
    long expireTime = seckillVouchers.getEndTime().getTime() - now.getTime();
    String lockKey = redisLock.tryLock(lockName, expireTime);

    try {
        // 不为空意味着拿到锁了，执行下单
        if (StrUtil.isNotBlank(lockKey)) {
            // 下单
            VoucherOrders voucherOrders = new VoucherOrders();
            voucherOrders.setFkDinerId(dinerInfo.getId());
            // Redis 中不需要维护外键信息
            //voucherOrders.setFkSeckillId(seckillVouchers.getId());
            voucherOrders.setFkVoucherId(seckillVouchers.getFkVoucherId());
            String orderNo = IdUtil.getSnowflake(1, 1).nextIdStr();
            voucherOrders.setOrderNo(orderNo);
            voucherOrders.setOrderType(1);
            voucherOrders.setStatus(0);
            long count = voucherOrdersMapper.save(voucherOrders);
            AssertUtil.isTrue(count == 0, "用户抢购失败");

            // ----------采用 Redis 解问题----------
            // 扣库存
            // long count = redisTemplate.opsForHash().increment(redisKey, "amount", -1);
            // AssertUtil.isTrue(count < 0, "该券已经卖完了");

            // ----------采用 Redis + Lua 解问题----------
            // 扣库存
            List<String> keys = new ArrayList<>();
            keys.add(redisKey);
            keys.add("amount");
            Long amount = (Long) redisTemplate.execute(redisScript, keys);
            AssertUtil.isTrue(amount == null || amount < 1, "该券已经卖完了");
        }
    } catch (Exception e) {
        // 手动回滚事物
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        // 解锁
        redisLock.unlock(lockName, lockKey);
        if (e instanceof ParameterException) {
            return ResultInfoUtil.buildError(0, "该券已经卖完了", path);
        }
    }

    return ResultInfoUtil.buildSuccess(path, "抢购成功");
}
```

## Redisson 分布式锁
Redisson 是一个高级的分布式协调 Redis 客服端，能帮助用户在分布式环境中轻松实现一些 Java 的对象 (Bloom filter, BitSet, Set, SetMultimap, ScoredSortedSet, SortedSet, Map, ConcurrentMap, List, ListMultimap, Queue, BlockingQueue, Deque, BlockingDeque, Semaphore, Lock, ReadWriteLock, AtomicLong, CountDownLatch, Publish / Subscribe, HyperLogLog)。

它适应于多种场景：分布式应用，分布式缓存，分布式回话管理，分布式服务（任务，延迟任务，执行器），分布式redis客户端。
![](https://camo.githubusercontent.com/a495784be1c7a933efec2c4734dcc5f00eec016817499df1780cab587ea79377/68747470733a2f2f67697465652e636f6d2f7a68616f2d7869616f6c6f6e67312f636c6f756465696d6167652f7261772f6d61737465722f696d672f313631353339303938373333392d62306661626434662d356663612d343366312d386132372d3366613631626330663862362e706e67)
在这里我们使用它分布式锁的功能。

添加依赖
```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
    <version>3.13.6</version>
</dependency>
```

引入Redisson对象
```java
@Resource
private RedissonClient redissonClient;
```

完成代码改造
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688310971485-8221d886-853e-41bc-80c6-4e7a0d4498fd.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)
运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688311104840-d95f523f-41ce-44fd-ae3a-1e9a785673b8.png)
从运行结果中可以看到此时一个用户确实是只能抢购一张代金券，一人一单问题得以解决。