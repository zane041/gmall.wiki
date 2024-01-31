# 一、项目介绍

此项目是一个B2C模式的电商系统，包含前台系统、后台管理系统、库存管理系统。

在线体验地址：

* 前端门户：[http://sph.atguigu.cn/](http://sph.atguigu.cn/ "http://sph.atguigu.cn/")
* 商家后台管理:[http://sph-admin.atguigu.cn/](http://sph-admin.atguigu.cn/)

# 二、整体业务简介
![输入图片说明](https://foruda.gitee.com/images/1705928600944763349/ad59884b_8154127.png "屏幕截图")
| 业务板块 | 解释                                           |
| ---------- | ------------------------------------------------ |
| 首页     | 静态页面，包含了商品分类，搜索栏，商品广告位。 |
| 全文搜索 | 通过搜索栏填入的关键字进行搜索，并列表展示     |
| 分类查询 | 根据首页的商品类目进行查询                     |
| 商品详情 | 商品的详细信息展示                             |
| 购物车   | 将有购买意向的商品临时存放的地方               |
| 单点登录 | 用户统一登录的管理                             |
| 结算     | 将购物车中勾选的商品初始化成要填写的订单       |
| 下单     | 填好的订单提交                                 |
| 订单服务 | 负责确认订单是否付款成功，并对接仓储物流系统。 |
| 支付服务 | 下单后，用户点击支付，负责对接第三方支付系统。 |
| 仓储物流 | 独立的管理系统，负责商品的库存。               |
| 后台管理 | 主要维护类目、商品、库存单元、广告位等信息。   |
| 秒杀     | 秒杀抢购完整方案                               |

# 三、核心技术
* **SpringBoot**：简化新Spring应用的初始搭建以及开发过程；
* **SpringCloud**：基于Spring Boot实现的云原生应用开发工具，SpringCloud使用的技术：（Spring Cloud Gateway、Spring Cloud Alibaba Nacos、Spring Cloud Alibaba Sentinel、Spring Cloud Task和Spring Cloud Feign等）
* **SpringBoot+SpringCloudAlibaba(Nacos，Sentinel)+Cloud OpenFeign**
* MyBatis-Plus：持久层框架，也依赖mybatis
* Redis：内存做缓存
* Redisson：基于redis的Java驻内存数据网格 - 框架；操作redis的框架
* RabbitMQ：消息中间件；大型分布式项目是标配；分布式事务最终一致性
* ElasticSearch+Kibana+Logstash/Filebeat 全文检索服务器+可视化数据监控：检索
* ThreadPoolExecutor+CompletableFuture：线程池来实现异步操作，提高效率
* Thymeleaf: 页面模板技术；JSP、服务端渲染；${}，前后分离
* Swagger2/Knife4J/YAPI：Api接口文档工具
* MinIO（私有化对象存储集群）：分布式文件存储 类似于OSS（公有）
* FastDFS：文件存储系统
* 支付宝支付：alipay.com
* MySQL：关系型数据库 {shardingSphere-jdbc 进行读写分离; 分库，分表}
* Lombok: 实体类的中get/set 生成的jar包
* natapp：内网穿透
* Docker：容器化技术; 生产环境Redis（运维人员）；快速搭建环境Docker run
* Git：代码管理工具；git使用，拉代码、提交、推送、合并、冲突解决
* Jenkins：持续集成工具（devops）：部署

# 四、微服务架构
![输入图片说明](https://foruda.gitee.com/images/1705928765808383369/ad803355_8154127.png "屏幕截图")

# 资料
资料：
    链接：https://pan.baidu.com/s/14a6uRz_5AltNcb1ckT0l8w?pwd=opm7 
    提取码：opm7