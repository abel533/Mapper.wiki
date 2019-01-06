# MyBatis 通用 Mapper4

[![Build Status](https://travis-ci.org/abel533/Mapper.svg?branch=master)](https://travis-ci.org/abel533/Mapper)
[![Maven central](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper/badge.svg)](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper)

通用 Mapper4 是一个可以实现任意 MyBatis 通用方法的框架，项目提供了常规的增删改查操作以及`Example` 相关的单表操作。通用 Mapper 是为了解决 MyBatis 使用中 90% 的基本操作，使用它可以很方便的进行开发，可以节省开发人员大量的时间。

## [**快速入门 - MyBatis 为什么需要通用 Mapper ?**](https://blog.csdn.net/isea533/article/details/83045335)

简介: 在早期项目文档中有过类似主题的内容，但是最近我自己看文档的时候发现一个问题，文档虽然很详细，但是并不适合初次接触的人。为了方便第一次听说，第一次尝试的开发人员了解通用 Mapper，补充此文档。

强烈建议初学者阅读本文，先从整体上了解 通用 Mapper，然后再通过下面的文档更深入的了解。

## [4.0 更新日志](4.0.changelog)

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
    -  [2.5 全局主键](2.5-genId)
3.  [配置介绍](3.config)
4.  代码生成器
    - [4.1 专用代码生成器](4.1.mappergenerator)
    - [4.2 通用代码生成器](4.2.codegenerator)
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

<img width="360" src="https://camo.githubusercontent.com/4af3ab81f88d87abfb9c67f9c6bba84047b079e1/68747470733a2f2f6d7962617469732e746b2f696d672f616c695f7061792e706e67" alt="支付宝" data-canonical-src="https://mybatis.tk/img/ali_pay.png">

微信

<img width="360" src="https://camo.githubusercontent.com/56a0b0aa0c09116cb0ef2f3ebe7f6d7103705a98/68747470733a2f2f6d7962617469732e746b2f696d672f77785f7061792e706e67" alt="微信" data-canonical-src="https://mybatis.tk/img/wx_pay.png">

## 想要获取该项目最新消息，可以关注下方公众号

<img width="360" src="https://user-images.githubusercontent.com/1787798/49347874-dfa26500-f6dc-11e8-937d-098678fc3a3d.jpg" alt="微信" data-canonical-src="https://user-images.githubusercontent.com/1787798/49347874-dfa26500-f6dc-11e8-937d-098678fc3a3d.jpg">

