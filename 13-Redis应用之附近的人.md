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
| GEOREDIUS| 返回以某点为圆心，距离为半径的其他位置元素 | GEOREDIuS key longitude latitude radius m|km/ft|mi [wITHCQORD] [WITHDIST] [WITHHASH] [COUNT count]  |
| GEORADIUSBYMEMBER| 跟GEOREDIuS一样，只不过圆心是给定的member元素 | GEORADIUSBYMEMBER key longitude latitude radius m |km/ft|mi [wITHCOORD] [WITHDIST] [WITHHASH] [COUNT count]  |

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