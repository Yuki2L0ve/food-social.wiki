下面介绍Feed功能的实现过程。
# Feed流
在互联网领域，尤其现在的移动互联网时代，Feed流产品是非常常见的，比如我们每天都会用到的朋友圈，微博，就是一种非常典型的Feed流产品，还有图片分享网站Pinterest，花瓣网等又是另一种形式的Feed流产品。除此之外，很多App的都会有一个模块，要么叫动态，要么叫消息广场，这些也是Feed流产品，可以说，Feed流产品是遍布天下所有的App中。
## 概念
Feed：Feed流中每一条状态或者是消息都是Feed，比如朋友圈中的一个状态就是一个Feed，微博中的一条微博就是Feed。

Feed流：Feed流（Feed Stream）是一种信息展示方式，它在社交媒体、新闻聚合、内容推荐平台等领域中非常常见。Feed流的核心思想是将内容以时间线的形式展示给用户，用户可以像浏览时间线一样浏览这些内容。

Timeline：Timeline其实是一种Feed流的类型，微博，朋友圈其实都是Timeline类型的Feed流，但是由于Timeline类型出现最早，使用最广泛，最为人熟知，因此也用Timeline来表示Feed流。

关注页Feed流：展示其他人的Feed消息的页面，比如朋友圈、微博首页等。

个人页Feed流：展示自己发送过来的Feed消息的页面，比如微信中的相册、微博个人页等。

## 特征
Feed流系统有一些典型的特点，比如：
* 时间顺序：Feed流中的内容通常按照发布时间排序，最新的内容排在最前面，用户可以实时看到最新的更新。
* 个性化：Feed流可以根据用户的兴趣和行为进行个性化推荐，展示用户可能感兴趣的内容。
* 动态更新：Feed流是动态的，内容会随着新内容的产生而实时更新，用户每次刷新都可能看到新的内容。
* 社交互动：在社交媒体中，Feed流不仅展示内容，还支持用户之间的互动，如点赞、评论、分享等。
* 无限滚动：Feed流支持无限滚动（Infinite Scrolling），用户可以不断向下滚动查看更多内容，而不需要分页。

## 应用场景
* 社交媒体：如Facebook、Instagram、Twitter等，用户的Feed流展示了好友或关注对象的最新动态。
* 新闻聚合：如Flipboard、Feedly等，用户可以订阅不同的新闻源，Feed流会聚合这些源的最新文章。
* 内容推荐平台：如YouTube、TikTok等，根据用户的观看历史和喜好推荐视频内容。
* 电商平台：如淘宝、京东等，用户的Feed流可能会展示推荐商品，以及用户关注店铺的上新信息。
* 企业内部应用：如企业内部的知识分享平台，员工可以在Feed流中分享文档、文章，同事可以进行评论和讨论。

## 分类
Feed流的分类有很多种，但最常见的分类有两种:
* Timeline：按发布的时间顺序排序，先发布的先看到，后发布的排列在最顶端，类似于微信朋友圈，微博等。这也是一种最常见的形式。产品如果选择Timeline类型，那么就是认为Feed流中的Feed不多，但是每个Feed都很重要，都需要用户看到。
* Rank：按某个非时间的因子排序，一般是按照用户的喜好度排序，用户最喜欢的排在最前面，次喜欢的排在后面。这种一般假定用户可能看到的Feed非常多，而用户花费在这里的时间有限，那么就为用户选择出用户最想看的Top N结果，场景的应用场景有图片分享、新闻推荐类、商品推荐等。

## 实现
解决Feed流最核心的两个问题:一个是存储，另一个是推送。

**存储**

因为该项目中Feed比较简单，就类比于空间说说，因此可以使用MysQL关系型数据库存储，如果对于数据结构比较复杂的Feed流就要使用NosQL数据库，这样存储更方便与高效，比如MongoDB或者HBase。

**推送**

在推送方案里面的，有三种方案，分别是:
* 拉方案：也称为读扩散，用户主动去拉取关注人的Feed内容
* 推方案：也成为写扩散，当用户添加Feed时，会自动将Feed通知给关注的人(优选)
使用Redis Sorted Sets(方便按时间排序Timeline）维护粉丝的Feed集合，当博主添加Feed时，主动将内容推送到粉丝集合中，这样用户可以很方便快速从集合中读取
* 推拉结合：比如微博，大部分用户的账号关系都是几百个，但是有个别用户是1000万以上才使用。

# 表结构设计
```SQL
CREATE TABLE `t_feed`  (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `content` VARCHAR(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '内容',
  `fk_diner_id` INT(11) NULL DEFAULT NULL,
  `praise_amount` INT(11) NULL DEFAULT NULL COMMENT '点赞数量',
  `comment_amount` INT(11) NULL DEFAULT NULL COMMENT '评论数量',
  `fk_restaurant_id` INT(11) NULL DEFAULT NULL,
  `create_date` DATETIME(0) NULL DEFAULT NULL,
  `update_date` DATETIME(0) NULL DEFAULT NULL,
  `is_valid` TINYINT(1) NULL DEFAULT NULL,
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = INNODB CHARACTER SET = utf8 COLLATE = utf8_general_ci ROW_FORMAT = DYNAMIC;
```

# 实现过程
添加Feed：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688370573141-567aca65-30bc-4e54-8d66-fe45b203dc31.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688370535594-9f4bd731-c3d6-45bd-a0b1-d26c72f4af3a.png)

使用异步消息队列，比如RabbitMQ，可以帮助你解耦应用程序的不同部分，使得耗时的任务（如推送Feed到大量粉丝）不会阻塞主线程，从而提升应用程序的性能和响应性。下面是如何使用RabbitMQ来改进这段代码的基本步骤：
1. 配置RabbitMQ：在你的应用程序中配置RabbitMQ的连接和所需的队列。
2. 发送消息到队列：修改代码，使得当有Feed需要推送给粉丝时，你只是发送一个消息到RabbitMQ队列，而不是直接推送Feed。
3. 处理队列消息：创建一个消息消费者，它会监听队列的消息，当接收到消息时，进行Feed推送的实际处理。

下面是一个简化的例子，展示了如何进行上述修改：
发送消息到RabbitMQ队列的代码：
```java
@Autowired
private AmqpTemplate amqpTemplate;

// 推送到粉丝的列表中 -- 使用异步消息队列
public void publishFeed(Feed feeds) {
    // 先获取粉丝 id 集合
    List<Integer> followers = findFollowers(feeds.getDinerInfo().getId());
    // 创建Feed消息
    FeedMessage feedMessage = new FeedMessage(feeds.getId(), followers);
    // 发送消息到队列
    amqpTemplate.convertAndSend("feedExchange", "feedRoutingKey", feedMessage);
}
```
在这个例子中，AmqpTemplate是Spring提供的一个用于发送消息到RabbitMQ的类。feedExchange是消息交换器的名称，feedRoutingKey是路由键。

消息消费者的代码：
```java
public class FeedMessageListener {

    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    // 处理从队列接收到的Feed消息
    public void onFeedMessage(FeedMessage feedMessage) {
        long now = System.currentTimeMillis();
        feedMessage.getFollowers().forEach(follower -> {
            String key = RedisKeyConstant.following_feeds.getKey() + follower;
            redisTemplate.opsForZSet().add(key, feedMessage.getFeedId().toString(), now);
        });
    }
}
```
在这个例子中，FeedMessageListener是一个消息监听器类，它有一个方法onFeedMessage用于处理接收到的消息。该方法从消息中获取Feed的ID和粉丝的ID列表，然后对每个粉丝执行之前直接执行的推送操作。

配置RabbitMQ监听器容器：
在Spring配置中，你需要配置一个监听器容器来监听消息并使用FeedMessageListener处理它们。
```java
@Bean
public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(ConnectionFactory connectionFactory) {
    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    factory.setConnectionFactory(connectionFactory);
    factory.setConcurrentConsumers(3); // 设置消费者数量
    factory.setMaxConcurrentConsumers(10); // 设置最大消费者数量
    return factory;
}
```
并且在FeedMessageListener上使用@RabbitListener注解来指定监听的队列。

这样，当publishFeed方法被调用时，它将Feed的信息发送到RabbitMQ队列。RabbitMQ的消费者将监听这个队列，并异步处理消息，将Feed推送到粉丝的列表中。这意味着publishFeed方法会立即返回，而不需要等待所有的Feed推送完成，从而大大提升了响应时间和系统的吞吐量。

![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688370550340-90329e4b-4d86-45be-a681-4e1a9a4eae2c.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688370560291-5e425e81-b709-4f7b-95ea-23c0db41bc58.png)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688370718292-7f659d5b-4a5d-48fa-b3da-31cc5800575c.png)

删除Feed：

注意这里只是逻辑删除Feed，即把MySQL数据库中表t_feeds中的字段is_valid设置成0，然后清空Redis中following_feeds。也就是说明我们并没有把MySQL数据库中表t_feeds删除哦。
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688372656467-3bd3afad-5abb-404c-9a96-aedf7382d1b4.png)
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688372623203-a4451bfb-6182-405d-a8ab-a4bc040b37a4.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

将当前的同步删除操作改为向消息队列发送消息的操作。当消息被消费时，消费者将负责从Redis中删除相应的Feed。这样可以减少对主线程的阻塞，提高系统的响应速度和吞吐量。
以下是使用RabbitMQ进行异步处理的基本步骤：

1. 配置RabbitMQ连接和模板：在你的应用程序中，你需要配置RabbitTemplate来建立与RabbitMQ的连接。
2. 定义消息队列和交换机：在RabbitMQ中，你需要定义一个交换机和队列，并设置它们之间的绑定关系。通常，你会在应用程序启动时或者在RabbitMQ管理界面中进行这些配置。
3. 发送消息到队列：在你的代码中，你将使用RabbitTemplate发送消息到队列。
4. 创建消费者监听消息：你需要创建一个或多个消费者来监听队列，当消息到达时执行删除Feed的操作。

假设你已经完成了前两步的配置，下面是如何修改你的代码来发送消息到RabbitMQ队列的示例：
```java
@Autowired
private RabbitTemplate rabbitTemplate;

// ...其他代码...

// 先获取我的粉丝
List<Integer> followers = findFollowers(dinerInfo.getId());
// 将移除Feed的任务发送到消息队列
followers.forEach(follower -> {
    // 创建消息对象，包含follower ID和feed ID
    Map<String, Object> message = new HashMap<>();
    message.put("followerId", follower);
    message.put("feedId", feeds.getId());
    
    // 发送消息到队列
    rabbitTemplate.convertAndSend("exchange_name", "routing_key", message);
});
```
这段代码中的exchange_name和routing_key需要替换成你在RabbitMQ中配置的交换机名称和路由键。

在RabbitMQ消费者端的代码可能会是这样：
```java
@RabbitListener(queues = "queue_name")
public void receiveMessage(Map<String, Object> message) {
    Integer followerId = (Integer) message.get("followerId");
    Integer feedId = (Integer) message.get("feedId");
    
    // 构建Redis的键
    String key = RedisKeyConstant.following_feeds.getKey() + followerId;
    // 在Redis中移除Feed
    redisTemplate.opsForZSet().remove(key, feedId);
}
```
在这里，queue_name是你的消费者监听的队列名称。确保RabbitListener注解的queues属性与你的队列名称匹配。


运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688372786177-e46ef587-134f-4da5-ad0e-fc316bc16ca9.png)

变更Feed：

考虑如下场景：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688373739984-66febc90-393b-4047-8f72-a11d7c5eeefb.png)
那么如何解决这个问题呢？
解决思路如下：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688374140410-0e94aa7f-29ef-43cf-8040-e7cdeee582d8.png)

代码如下：

FeedController中的updateFollowingFeeds方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688378241783-5f1931c1-f8c2-41a2-ac83-2aa389c870fe.png)

FeedService中的updateFollowingFeeds方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688378218282-56e3b2c9-02a9-4506-83d6-5ec6a269e9de.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

FollowService中的follow方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688378298127-d776ea7b-5742-4474-96b1-b6b726639a19.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

FollowService中的sendSaveOrRemoveFeed方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688378311901-d9a7ac1d-59b2-441a-92f9-c65b7e21cf1d.png)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688378192585-cfab4012-9929-48a9-9a6c-a8ca29145423.png)


粉丝查询他所关注的博主的推送Feed内容

FeedsController中的selectForPage方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688381173814-81bdb615-cba1-4c60-b652-b67fea7c127b.png)

FeedsService中的selectForPage方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688381221609-8edfb755-5e7d-48b6-9128-2be3ba2afc9b.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688381454079-74b02d8e-0500-440e-ae4e-f37b406524fe.png)