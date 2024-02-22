下面介绍附近的人这个功能的实现过程。
# 需求分析
各种社交软件里面都有附件的人的需求，在该应用中，我们查询附近1公里的食客，同时只需查询出20个即可。

# 设计思路
解决基于地理位置的搜索，很多数据库品牌都支持：MySQL、MongoDB、Redis等都能支持地理位置的存储。
* 当用户登录应用时，或者保持用户登录后用户在使用应用时，客户端是可以时刻获取用户位置信息的(前提是用户要开启位置获取的权限)，客户端获取到最新的地理位置后，上传到后端服务器进行更新。
* 当用户点击Near Me功能时，那么通过后台就可以以当前用户的位置为圆点，距离为半径查询相关的用户展示即可完成。

# Redis Geo
在Redis中，在有序集合以及GeoHash的基础上实现了Geo类型表示地理空间信息。GeoHash是将经纬度进行编码，使二维信息变为一维信息的一种算法。下面我们就来介绍Redis中Geo类型相关的常用指令。
|  命令   | 功能  | 参数  |
|  ----  | ----  | ----  |
| GEOADD  | 添加地理位置 | GEOADD key longitude latitude member [longitude latitude member ...]  |
| GEODIST  | 两点间的距离 | GEODIST key member1 member2 [unit]  |
| GEOHASH| 返回标准的Geohash值 | GEOHASH key member[member ...]  |
| GEOPOS| 返回key中给定元素的位置信息(经纬度) | GEOPQS key member[member...]  |
| GEORADIUS| 返回以某点为圆心，距离为半径的其他位置元素 | GEORADIUSkey longitude latitude radius m|km/ft|mi [wITHCQORD] [WITHDIST] [WITHHASH] [COUNT count]  |
| GEORADIUSBYMEMBER| 跟GEORADIUS一样，只不过圆心是给定的member元素 | GEORADIUSBYMEMBER key longitude latitude radius m |km/ft|mi [wITHCOORD] [WITHDIST] [WITHHASH] [COUNT count]  |


 Redis 的 Geo（Geospatial）数据结构是 Redis 3.2 版本引入的一个扩展，它允许用户在 Redis 中存储地理位置信息，并执行基于地理位置的查询。Geo 数据结构支持两种类型的地理位置信息：点（Point）和半径（Radius）。点由经度和纬度坐标表示，而半径查询允许用户查找在给定半径内的其他点。

**用途**：
1. **地理位置存储**：可以存储地理位置的坐标，如商家、用户位置等。
2. **附近查询**：可以查询指定位置附近的实体，如附近的餐厅、酒店、用户等。
3. **范围查询**：可以查询在特定范围内的实体，如在某个区域内的所有用户。

**使用方法**：
Redis Geo 提供了一系列的命令来操作 Geo 数据结构，以下是一些常用的命令：

- `GEOADD`：向 Geo 数据结构中添加一个或多个位置。
- `GEOPOS`：获取一个或多个位置的坐标。
- `GEORADIUS`：查询给定位置周围指定半径内的实体。
- `GEORADIUSBYMEMBER`：查询给定成员周围指定半径内的实体。
- `GEODIST`：计算两个位置之间的距离。

**示例**：

假设我们有一个餐厅列表，我们想要存储每个餐厅的位置，并能够查询附近的餐厅。以下是如何使用 Redis Geo 命令的示例：

```bash
# 添加位置
GEOADD restaurants 13.3613889 -86.723889 "Restaurant A" 13.3763889 -86.7425 "Restaurant B"

# 获取位置
GEOPOS restaurants Restaurant A Restaurant B

# 查询附近餐厅
GEORADIUS restaurants 13.3613889 -86.723889 1 km WITHDIST

# 查询特定餐厅附近的餐厅
GEORADIUSBYMEMBER restaurants "Restaurant A" 1 km WITHDIST

# 计算距离
GEODIST restaurants "Restaurant A" "Restaurant B"
```

**使用场景**：
- **本地搜索**：如地图服务中的“附近”功能，可以查询用户附近的餐厅、商店、加油站等。
- **位置跟踪**：在移动应用中，可以跟踪用户的位置，并提供基于位置的服务，如推荐附近的活动或景点。
- **物流和配送**：物流公司可以使用 Geo 数据结构来优化配送路线，找到最近的配送点。

Redis Geo 的引入极大地丰富了 Redis 在地理位置数据处理方面的能力，使得 Redis 不仅可以用于传统的缓存和消息队列，还可以用于构建复杂的地理位置相关的应用。

这里值得讲一下GEOHASH的用法：

 Redis 中的 GeoHash 是一种用于表示地理位置的编码方式，它将二维的经纬度坐标映射到一个字符串上。GeoHash 的主要特点是能够快速地进行空间邻近性查询，这对于需要处理大量地理位置数据的应用非常有用。GeoHash 的编码通常是一个长度可变的字符串，长度越长，表示的精度越高。
GeoHash将二维的经纬度转换成字符串，比如下图展示了北京9个区域的GeoHash字符串，分别是WX4ER，WX4G2、WX4G3等等，每一个字符串代表了某一矩形区域。也就是说，这个矩形区域内所有的点（经纬度坐标）都共享相同的GeoHash字符串，这样既可以保护隐私（只表示大概区域位置而不是具体的点），又比较容易做缓存，比如左上角这个区域内的用户不断发送位置信息请求餐馆数据，由于这些用户的GeoHash字符串都是WX4ER，所以可以把WX4ER当作key，把该区域的餐馆信息当作value来进行缓存，而如果不使用GeoHash的话，由于区域内的用户传来的经纬度是各不相同的，很难做缓存。


![](https://cdn.nlark.com/yuque/0/2024/png/32812451/1708574480612-51a23726-162c-4ed9-8e2f-ff3e7381730b.png?x-oss-process=image%2Fresize%2Cw_464%2Climit_0)

**用途**：
1. **空间索引**：GeoHash 可以用于构建空间索引，以便快速查询特定区域内的元素。
2. **邻近查询**：可以基于 GeoHash 编码查询附近的元素，这对于实现“附近的人”或“附近的地点”等功能非常有用。
3. **数据分片**：GeoHash 编码可以用于数据分片，将地理位置数据分布到不同的服务器或数据库分片中。

**用法**：

Redis 提供了 `GEOHASH` 命令来获取给定位置的 GeoHash 编码。这个命令返回的是一个字符串，表示该位置的 GeoHash 编码。

**示例**：

假设我们有一个餐厅列表，我们想要为每个餐厅生成 GeoHash 编码，并查询某个区域内的餐厅。以下是如何使用 Redis `GEOHASH` 命令的示例：

```bash
# 添加位置
GEOADD restaurants 13.3613889 -86.723889 "Restaurant A" 13.3763889 -86.7425 "Restaurant B"

# 获取位置的 GeoHash 编码
GEOHASH restaurants Restaurant A Restaurant B

# 查询附近餐厅
# 假设我们想要查询 Restaurant A 附近 1 公里内的餐厅
GEORADIUS restaurants 13.3613889 -86.723889 1 km

# 查询特定区域内的餐厅
# 假设我们有一个 GeoHash 编码 "sx1b4p02c9"，我们想要查询这个编码覆盖的区域内的餐厅
GEORADIUSBYMEMBER restaurants sx1b4p02c9 1 km
```

在这个例子中，我们首先使用 `GEOADD` 命令添加了两个餐厅的位置。然后，我们使用 `GEOHASH` 命令获取了这些餐厅的 GeoHash 编码。最后，我们使用 `GEORADIUS` 和 `GEORADIUSBYMEMBER` 命令来查询附近或特定区域内的餐厅。

**使用场景**：
- **社交网络**：在社交网络中，用户可以查看附近的人或地点，这通常需要基于 GeoHash 的邻近查询。
- **本地服务**：本地服务应用（如 Uber、滴滴出行）需要根据用户的位置提供服务，GeoHash 可以帮助这些应用快速找到附近的司机或服务点。
- **地理信息系统（GIS）**：GIS 应用需要处理大量的地理位置数据，GeoHash 提供了一种高效的空间索引和查询方法。

GeoHash 的使用简化了地理位置数据的处理，使得 Redis 成为处理这类数据的强大工具。通过 GeoHash，开发者可以构建出高效的位置服务和地理空间分析应用。

# 实现过程
**更新食客坐标**

NearMeController中的updateDinerLocation方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688461044314-b47de7fe-f466-4206-a045-eb8fcd14f0ac.png)

NearMeService中的updateDinerLocation方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688461078610-ba43d351-85f9-4ceb-8ae3-0b6205c64e0e.png)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688461129351-5f833fc1-5d4e-4a63-b20c-f81a0a575259.png)

**获取附近的人**

NearMeController中的findNearMe方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688466204558-57559f30-0de3-40ac-9ba9-f30f3d4db1ee.png)

NearmeService中的findNearMe方法：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688466267658-48f797cc-1287-4e48-8bc8-50bce84acf78.png?x-oss-process=image%2Fresize%2Cw_937%2Climit_0)

运行效果：
![](https://cdn.nlark.com/yuque/0/2023/png/32812451/1688466468508-ecac0a5d-a6f6-4541-8366-1d3ca0dc29e9.png)