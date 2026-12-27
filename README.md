# Trinity · 博客 / 视频 / 商城三合一系统

[English](README.en.md)

Trinity 是基于 Spring Boot 的多模块 Java Web 项目，将博客、视频播放和购物系统组织在一起，并使用 RabbitMQ 实现简单聊天室演示。各功能模块独立组织，公共逻辑放在 commons 模块中。

## 功能

- **博客：** 注册与登录、文章管理、标签、分类、评论、Markdown 富文本，支持插入图片和视频。
- **视频：** 使用 Artplayer 播放 MP4、OGG、WebM 等格式；提供速度调节、画面截图、镜像翻转及下载功能。视频上传与管理模块位于 video。
- **商城：** 商品详情、数量选择、购物车、订单管理，以及支付宝沙箱支付演示。原设计在确认购物车商品后生成订单总金额并跳转至沙箱支付页；不等同于正式支付系统。
- **聊天室：** 基于 RabbitMQ 的消息功能演示。

## 模块与技术

| 模块 | 用途 |
| --- | --- |
| [commons/](commons/) | 公共模型与依赖 |
| [main/](main/) | 博客、文章、评论、消息等 |
| [shop/](shop/) | 商城、购物车、订单与支付沙箱 |
| [video/](video/) | 视频上传、播放、下载与管理 |
| [pom.xml](pom.xml) | Maven 父工程与依赖配置 |

前端：Bootstrap、Semantic UI、Editor.md、Artplayer、tocbot、Typo.css、Prism、H-ui、Font Awesome、animate.css。  
后端：Java（原项目使用 IBM Semeru Runtimes）、Spring Boot、Thymeleaf、MyBatis、MariaDB、Redis、RabbitMQ、Apache Shiro、Druid、PageHelper、Lombok、Fastjson、CommonMark、Apache Maven 和支付宝沙箱。

## 开发与运行

父工程由 Maven 管理，编译配置目标为 Java 8；部分子模块依赖可能需要更新的运行环境。请以 [pom.xml](pom.xml) 和各模块 POM 的兼容性为准。仓库提供 Maven Wrapper。

1. 在独立开发环境安装兼容 JDK 与 Maven。
2. 按各模块的应用配置准备独立 MariaDB、Redis、RabbitMQ 等服务，支付使用自己的沙箱配置；不要使用仓库中遗留的账号、数据库或真实支付凭据。
3. 可从仓库根目录尝试 `mvn verify` 检查父工程及子模块。
4. 入口类为 main 模块的 `TrinityMainApplication`、shop 的 `TrinityShopApplication` 和 video 的 `TrinityVideoApplication`。构建与启动时应逐个检查模块和其依赖服务，而非假定所有模块均可直接启动。

原 README 记录过 Shiro 与多轮 SHA-256 处理的认证方案；这不构成当前密码安全性证明，实际部署需要重新评估认证、数据存储和支付安全。未在本次文档整理中运行真实数据库、支付或对外服务。

## 截图

<details><summary>展开查看原项目界面</summary>

### 注册界面

![注册界面](%E5%9B%BE%E7%89%87.png)

### 登录界面

![登录界面](%E5%9B%BE%E7%89%872.png)

### 博客首页

![博客首页](%E5%9B%BE%E7%89%873.png)

### 文章界面

![文章界面](%E5%9B%BE%E7%89%8711.png)

### 视频播放

![视频播放](%E5%9B%BE%E7%89%874.png)

### 商品购买

![商品购买](%E5%9B%BE%E7%89%875.png)

### 评论区

![评论区](%E5%9B%BE%E7%89%8712.png)

### 聊天室

![聊天室](%E5%9B%BE%E7%89%876.png)

### 购物车

![购物车](%E5%9B%BE%E7%89%877.png)

### 订单管理

![订单管理](%E5%9B%BE%E7%89%8713.png)

### 视频管理

![视频管理](%E5%9B%BE%E7%89%8710.png)

### 文章管理

![文章管理](%E5%9B%BE%E7%89%879.png)

</details>

## 本地模块联调路线

```bash
mvn -version
mvn verify
```

构建前先准备独立测试 MariaDB、Redis；博客消息功能还使用 RabbitMQ。各模块的 [main 配置](main/src/main/resources/application.properties)、[video 配置](video/src/main/resources/application.properties)、[shop 配置](shop/src/main/resources/application.properties) 中有 `spring.datasource.druid.*` 等连接参数，必须在本机替换为新测试实例的值。若未掌握所需表结构，不要直接连接历史业务数据库。

源码配置默认端口分别是 main（8080）、video（8081）、shop（8082）。从 IDE 选择各模块的 Spring Boot main 类逐个启动，等日志明确显示成功后再访问本地对应端口。例如先在 main 检查博客首页和文章界面，video 只用自己拥有的小视频测试，shop 先验证购物车及订单，再决定是否使用独立支付沙箱。预期结果是各模块分别响应并能使用其已配置的服务；此次未实测这些流程。

若编译报 Java class version 或依赖不兼容，先核对父 POM 编译目标和模块实际运行要求。端口被占用时修改本地 `server.port`，并同步检查跨模块链接。

## 鸣谢与许可

本项目参考 [简而美的个人博客系统](https://gitee.com/dreamchasers/myblog)。

All of the source code to this product is available under AGPL-v3. Copyright © 2023 谈翰文. 许可证见 [LICENSE](LICENSE)（AGPL-3.0 或后续版本）；修改后向网络用户提供服务时，应遵循许可证要求。

原 README 的交流与支持信息保留在历史版本，项目维护请优先通过 GitHub Issues。

