# MyBatis 通用 Mapper4

[![Build Status](https://travis-ci.org/abel533/Mapper.svg?branch=master)](https://travis-ci.org/abel533/Mapper)
[![Maven central](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper/badge.svg)](https://maven-badges.herokuapp.com/maven-central/tk.mybatis/mapper)
[![Dependency Status](https://www.versioneye.com/user/projects/593212c722f278006540a1d1/badge.svg?style=flat)](https://www.versioneye.com/user/projects/593212c722f278006540a1d1)

通用 Mapper4 是一个可以实现任意 MyBatis 通用方法的框架，项目提供了常规的增删改查操作以及`Example` 相关的单表操作。通用 Mapper 是为了解决 MyBatis 使用中 90% 的基本操作，使用它可以很方便的进行开发，可以节省开发人员大量的时间。

## [4.0 更新日志](4.0.changelog)

此次更新最大的变化是项目结构调整了，将原来的 mapper 拆分成了 core, base, extra, generator, spring 五个子模块，将独立的 mapper-weekend 和 spring-boot-starter 项目添加到 mapper 中作为两个子项目，拆分后的整个项目如下：

- all - 为了方便开发人员使用，屏蔽模块细节，提供的整合，下面两个子模块是具体实现，具体包含了 core, base, extra, generator, spring, weekend 六个项目。
  - dependencies - 以依赖方式整合，包含 tk.mybatis:mapper 的完整功能。
  - mapper - 通过 maven-shade-plugin 打包整合，和原来的 tk.mybatis:mapper 完全一样，并且 Maven 坐标就是 tk.mybatis:mapper。
- base - 所有 `Mapper<T>` 等接口的实现，独立出来后方便整体替换这部分实现。
- core - 通用 Mapper 的核心，依赖 core 可以实现自己的通用方法，base 就是以此为依赖的一种实现。
- extra - base 方法扩展，提供有局限性的通用接口。
- generator - 代码生成器，包含了通用 Mapper 代码生成器和一个通用的全功能代码生成器插件。
- spring - 通用 Mapper 和 Spring 集成需要的关键类，重写了 MyBatis 几个实现类。
- spring-boot-starter - 通用 Mapper 和 Spring Boot 集成。
- weekend - 基于 Java8 方法引用的 Example 替代对象 Weekend，可以避免字符串形式的字段名。

**更新内容较多，点击[4.0 更新日志](4.0.changelog)查看完整内容。**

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

![支付宝](http://mybatis.tk/images/alipay.png)

微信

![微信](http://mybatis.tk/images/weixinpay.png)

## 想要获取该项目最新消息，可以关注下方公众号

![微信公众号](http://mybatis.tk/images/wxgzh.jpg)