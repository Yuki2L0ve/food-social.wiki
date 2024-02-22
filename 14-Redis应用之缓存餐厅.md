下面介绍缓存餐厅这个功能的实现过程。
# 缓存概念
缓存是介于应用程序和物理数据源之间，其作用是为了降低应用程序对物理数据源访问的频次，从而提高了应用的运行性能。缓存内的数据是对物理数据源中的数据的复制，应用程序在运行时从缓存读写数据，在特定的时刻或事件会同步缓存和物理数据源的数据。比如我们通常是直接查询MysQL数据库，那在高并发情况下，大量查询MysQL数据库会导致数据库性能变慢，因此我们在应用层与MysQL之间搭建一个Cache层，让请求先访问cache，这样就能大大降低数据库的压力，提高性能。

# 分布式概念
在分布式系统开发中，系统与系统之间都属于进程级别，缓存系统也能跨进程叫分布式缓存，市面上分布式缓存技术有Memcached和Redis这两种。二者区别大致如下:

**性能**
* 平均到单核的性能，在单条数据不大时，Redis更快。以前因为Redis是单线程的，只能使用一个核。而Memcached是多线程的，所以对一个实例来说，性能上肯定是Memcached占优势。但现在Redis 6.x 已经支持多线程，Redis 在这点也没劣势了。
* memcached可通过单个可执行文件和TCP端口使用多个内核，而无需客户端的帮助的多线程、非阻塞 IO 模式。memcached可以更快地获得大约100k的大值数据。Redis最近对大值（不稳定的分支）进行了很多改进，但是在这种场景下，memcached仍然更快（不过这个回答已经是很多年前了，现在优化的应该也没劣势了）。 这里的重点是：任何一个查询都不应该成为它们每秒可以提供的查询的瓶颈。

**内存空间利用率**
* 对于简单的键/值对，memcached的内存利用率更高。
* 而如果Redis采用hash结构存储键/值对，由于其组合式的压缩，其内存利用率会高于Memcached。

**可靠性**
* MemCached 不支持数据持久化，断电或重启后数据消失，所以只能作为缓存使用，但其稳定性是有保证的。
* Redis 支持数据持久化和数据恢复，允许单点故障，但是同时也会付出性能的代价。这样启动更快，不需要从关系数据库加载数据，从自己的 dump 文件加载即可。


**应用场景**
* Memcached：动态系统中减轻数据库负载，提升性能；做缓存，适合多读少写。
* Redis：适用于对读写效率要求都很高，数据处理业务复杂和对安全性要求较高的系统。

**需要慎重考虑的地方**
* Memcached 单个 KV 大小有限，一个 V 最大只支持 1M，而 Redis 最大支持 512M。
* Memcached 只做缓存，对可靠性无要求；而 Redis 更倾向于内存数据库，因此对对可靠性方面要求比较高
* Memcached 只是个单一 KV 缓存；而 Redis 则是一个数据结构内存数据库，支持多种数据类型，因此 Redis 除单纯缓存作用外，还可以处理一些简单的逻辑运算，Redis 不仅可以缓存，而且还可以作为数据库用
* Redis 还可集群分布式，即集群本身均衡客户端请求，各个节点可以交流，可拓展行、可维护性更强大。而 Memcached 的集群则需通过第三方才能搭建

# 存储方式
使用Redis做缓存的话，数据的存储结构有两种，一种采用`strings`存储，另外使用`hashes`存储。那使用哪种更好呢?得具体情况具体分析:
* `strings`存储比较简单的，固定的数据，比如存储一个简单的用户信息(用户名、昵称、头像、年龄等)。存储时需要将数据进行序列化，获取时要反序列化。在数据量较小的情况下还是可以忽略这种开销的。
* 但如果存储的的数据可能某些属性会有些变化，比如餐厅数据中，它有likeVotes(喜欢)和dislikeVotes(不喜欢)的数量，这类变的数据，那么我们采用`hashes`会更好，而且存储的时候没有序列化开销。
* 官方推荐使用`hashes`。

# 实现过程
## 准备工作
创建t_restaurants数据表，同时导入21W餐厅数据（数据进行了脱敏)。直接运行t_restaurants.sql SQL文件即可。

编写Restaurant实体类：
```java
package com.example.commons.model.pojo;

import com.example.commons.model.base.BaseModel;
import io.swagger.annotations.ApiModelProperty;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

@Getter
@Setter
@ToString
public class Restaurant extends BaseModel {
    
    @ApiModelProperty("英文名称")
    private String name;
    @ApiModelProperty("中文名称")
    private String cnName;
    @ApiModelProperty("纬度")
    private Float x;
    @ApiModelProperty("经度")
    private Float y;
    @ApiModelProperty("位置-英文")
    private String location;
    @ApiModelProperty("位置-中文")
    private String cnLocation;
    @ApiModelProperty("商圈")
    private String area;
    @ApiModelProperty("电话")
    private String telephone;
    @ApiModelProperty("邮箱")
    private String email;
    @ApiModelProperty("官网")
    private String website;
    @ApiModelProperty("菜系")
    private String cuisine;
    @ApiModelProperty("均价，不显示具体金额")
    private String averagePrice;
    @ApiModelProperty("介绍")
    private String introduction;
    @ApiModelProperty("缩略图")
    private String thumbnail;
    @ApiModelProperty("喜欢")
    private int likeVotes;
    @ApiModelProperty("不喜欢")
    private int dislikeVotes;
    @ApiModelProperty("城市")
    private Integer cityId;

}
```

## 添加餐厅缓存
将餐厅添加到缓存时有全量添加和增量添加。
### 全量添加
在某些特殊情况，比如初始化数据或缓存出现异常，没有将数据进行同步时，这时需要进行全量的数据同步。
全量同步方式有两种：
1. 逐条插入
2. 批量插入

下面对两种方式进行对比：

**逐条插入**

逐条插入就是遍历数据集，使用redisTemplate.opsForHash().putAll(key, restaurantMap)，插入即可。
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688477087340-f64beefb-f121-4e0f-bdaf-d098a6d639d9.png)

**批量插入**

批量插入使用`pipeline`指令完成。
Redis是一种基于客户端-服务端模型以及请求/响应协议的TCP服务。当请求进来以后，都是经过服务器进行返回，那如果服务器没有响应时，那么其他请求进入等待。这时服务器也无法处理新请求，那有没有办法解决呢?使用管道就能解决，即:将多个命令发送到服务器，而不用等待回复，最后在一个步骤中读取该答复。这种技术应用非常广泛比如MySQL的批量插入就如此。

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688477433745-21685ea1-64d6-476b-9d62-c9776cfd8626.png)

### 增量添加
当后台系统审核新餐厅通过以后，将数据写入Redis中，核心代码如下：
```java
Map<String，0bject> restaurantMap = BeanUtil.beanToMap( restaurant);
string key = RedisKeyConstant.restaurants.getKey( ) + restaurant.getId( );redisTemplate.opsForHash( ).putAll(key，restaurantMap);
```

## 更新餐厅缓存
后台修改餐厅信息时（审核通过后)，要进行修改，核心代码如下:
```java
//根据ID信息，查询餐厅信息
//审核
//审核通过
//更新缓存
Map<String，object> restaurantMap = BeanUtil.beanToMap( restaurant);
String key = RedisKeyConstant.restaurants.getKey() + restaurant.getId();redisTemplate.opsForHash( ). putAll( key, restaurantMap);
```

当客户端食客给餐厅投票时（喜欢/不喜欢餐厅)，要记得修改餐厅的likeVotes或dislikeVotes字段跟修改餐厅不一样的地方就是，只需要修改其中likeVotes和dislikeVotes属性，不需要整体进行修改
```java
string key = RedisKeyConstant.restaurants.getKey() + restaurant. getld();redisTemplate.opsForHash( ) .increment (key,"likeVotes",1);
redisTemplate.opsForHash( ).increment(key,"dislikeVotes",1);
```

当用户查询餐厅时，如果餐厅没有，会查询数据，然后在更新缓存。

## 读取餐厅信息
RestaurantMapper：
```java
// 根据餐厅 ID 查询餐厅信息
@Select("select id, name, cnName, x, y, location, cnLocation, area, telephone, " +
        "email, website, cuisine, average_price, introduction, thumbnail, like_votes," +
        "dislike_votes, city_id, is_valid, create_date, update_date" +
        " from t_restaurants where id = #{id}")
Restaurant findById(@Param("id") Integer id);
```

RestaurantService：
```java
package com.example.restaurants.service;

import cn.hutool.core.bean.BeanUtil;
import com.example.commons.constant.RedisKeyConstant;
import com.example.commons.model.pojo.Restaurant;
import com.example.commons.utils.AssertUtil;
import com.example.restaurants.mapper.RestaurantMapper;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import javax.annotation.Resource;
import java.util.LinkedHashMap;

@Service
@Slf4j
public class RestaurantService {

    @Resource
    public RestaurantMapper restaurantMapper;
    @Resource
    public RedisTemplate redisTemplate;

    /**
     * 根据餐厅 ID 查询餐厅数据
     *
     * @param restaurantId
     * @return
     */
    public Restaurant findById(Integer restaurantId) {
        // 请选择餐厅
        AssertUtil.isTrue(restaurantId == null, "请选择餐厅查看");
        // 获取 Key
        String key = RedisKeyConstant.restaurants.getKey() + restaurantId;
        // 获取餐厅缓存
        LinkedHashMap restaurantMap = (LinkedHashMap) redisTemplate.opsForHash().entries(key);
        // 如果缓存不存在，查询数据库
        Restaurant restaurant = null;
        if (restaurantMap == null || restaurantMap.isEmpty()) {
            log.info("缓存失效了，查询数据库：{}", restaurantId);
            // 查询数据库
            restaurant = restaurantMapper.findById(restaurantId);
            if (restaurant != null) {
                // 更新缓存
                redisTemplate.opsForHash().putAll(key, BeanUtil.beanToMap(restaurant));
            } else {
                // 写入缓存一个空数据，设置一个失效时间，60s
            }
        } else {
            restaurant = BeanUtil.fillBeanWithMap(restaurantMap,
                                                  new Restaurant(), false);
        }
        return restaurant;
    }

}
```

RestaurantController：
```java
package com.example.restaurants.controller;

import com.example.commons.model.domain.ResultInfo;
import com.example.commons.model.pojo.Restaurant;
import com.example.commons.utils.ResultInfoUtil;
import com.example.restaurants.service.RestaurantService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;
import javax.servlet.http.HttpServletRequest;

@RestController
public class RestaurantController {

    @Resource
    private RestaurantService restaurantService;
    @Resource
    private HttpServletRequest request;

    /**
     * 根据餐厅 ID 查询餐厅数据
     *
     * @param restaurantId
     * @return
     */
    @GetMapping("{restaurantId}")
    public ResultInfo<Restaurant> findById(@PathVariable Integer restaurantId) {
        Restaurant restaurant = restaurantService.findById(restaurantId);
        return ResultInfoUtil.buildSuccess(request.getServletPath(), restaurant);
    }

}
```