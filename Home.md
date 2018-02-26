# MyBatis 通用 Mapper4

[![Build Status](https://travis-ci.org/abel533/Mapper.svg?branch=master)](https://travis-ci.org/abel533/Mapper)
[![Maven central](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper/badge.svg)](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper)
[![Dependency Status](https://www.versioneye.com/user/projects/593212c722f278006540a1d1/badge.svg?style=flat)](https://www.versioneye.com/user/projects/593212c722f278006540a1d1)

通用 Mapper4 是一个可以实现任意 MyBatis 通用方法的框架，项目提供了常规的增删改查操作以及`Example` 相关的单表操作。通用 Mapper 是为了解决 MyBatis 使用中 90% 的基本操作，使用它可以很方便的进行开发，可以节省开发人员大量的时间。

## 通用 Mapper 4 和 3 的区别

1.  最大的区别就是 mapper4 把 mapper3 拆成了 base, core, extra,generator, spring 5个项目，并且把 weekend 和 spring-boot-starter 两个项目也加入进来。
2.  Mapper 4 默认不需要任何配置，自动注册接口（不需要 `mappers` 参数），需要基类接口标记 `@RegisterMapper` 注解。
3.  在常规用法中，还可以直接引入 `tk.mybatis:mapper:版本号`，升级版本即可。
4.  拆分项目后，除了第 3 条的常规方法外，还可以按需配置依赖，核心只需要一个 `core`，其他的都是在此基础上进行的扩展、方法实现或者集成。
5.  和 spring 集成的更彻底，不会出现以前的一些常见问题。

## 使用文档

初次使用时，请按照下面的文档顺序依次阅读，使用中遇到的问题时，可以参考相应的文档来查看。

1.  [集成通用 Mapper](1.integration)
    -  [1.1 Java 编码方式](1.1-java)
    -  [1.2 和 Spring 集成](1.2-spring)
    -  [1.3 和 Spring Boot 集成](1.3-spring-boot)
2.  [对象关系映射](2.orm)
    -  [2.1 简单示例](2.1-simple)
    -  [2.2 数据库映射](2.2-mapping)
    -  [2.3 主键策略](2.3-generatedvalue)
    -  [2.4 乐观锁](2.4-version)
3.  [配置介绍](3.config)
4.  [代码生成器](4.generator)
5.  [扩展通用接口](5.extend)
6.  [Example 用法](6.example)
7.  其他配置和用法
    - [7.1 二级缓存配置](7.1.cache)
    - [7.2 TypeHandler 用法](7.2.typehandler)
8.  [常见问题](faq)
9.  [更新日志](changelog)

## 捐赠

项目的发展离不开你的支持，请作者喝杯咖啡吧！

支付宝

![支付宝](http://mybatis.tk/images/alipay.png)

微信

![微信](http://mybatis.tk/images/weixinpay.png)

## 想要获取该项目最新消息，可以关注下方公众号

![微信公众号](http://mybatis.tk/images/wxgzh.jpg)