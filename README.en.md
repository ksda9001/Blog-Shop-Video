# Trinity · Blog, Video and Shopping System

[简体中文](README.md)

Trinity is a multi-module Java web project built with Spring Boot. It combines a blog, video player and shopping application with a small RabbitMQ-based chat demonstration. Common code resides in the commons module.

## Features

- **Blog:** Registration and sign-in, article administration, tags, categories, comments, Markdown content, images and embedded video.
- **Video:** Artplayer-based MP4, OGG and WebM playback, speed control, screenshots, mirroring and downloads; a separate upload and administration module.
- **Shop:** Product details, quantity selection, cart, order management and Alipay sandbox payment demonstration. The flow calculates a cart order total before redirecting to the sandbox payment page. It is not a production payment system.
- **Chat:** A basic RabbitMQ messaging demonstration.

## Modules and stack

| Module | Purpose |
| --- | --- |
| [commons/](commons/) | Shared models and dependencies |
| [main/](main/) | Blog, articles, comments and messages |
| [shop/](shop/) | Store, cart, orders and sandbox payment |
| [video/](video/) | Upload, playback, download and video management |
| [pom.xml](pom.xml) | Maven parent and dependency configuration |

Frontend: Bootstrap, Semantic UI, Editor.md, Artplayer, tocbot, Typo.css, Prism, H-ui, Font Awesome and animate.css.  
Backend: Java (the original project used IBM Semeru Runtimes), Spring Boot, Thymeleaf, MyBatis, MariaDB, Redis, RabbitMQ, Apache Shiro, Druid, PageHelper, Lombok, Fastjson, CommonMark, Apache Maven and Alipay sandbox.

## Development

The Maven parent compiles for Java 8, but some submodule dependencies may require a newer runtime. Review [pom.xml](pom.xml) and each module POM for compatibility. Maven Wrapper files are included.

1. Prepare a compatible JDK and Maven in an isolated development environment.
2. Configure independent MariaDB, Redis and RabbitMQ instances according to each module's application configuration; use your own payment sandbox. Do not reuse old committed credentials or real payment credentials.
3. Try `mvn verify` from the repository root to check the parent and module builds.
4. The application entry points are `TrinityMainApplication`, `TrinityShopApplication` and `TrinityVideoApplication` in the respective modules. Validate each module and its service dependencies rather than assuming they all start unchanged.

The original README describes Shiro and repeated SHA-256 processing for authentication. This is not proof of modern password security; review authentication, storage and payment handling before a real deployment. No new build, database, payment or production service was tested in this documentation pass.

## Screenshots

<details><summary>Expand original project screenshots</summary>

### Registration

![Registration](%E5%9B%BE%E7%89%87.png)

### Sign-in

![Sign-in](%E5%9B%BE%E7%89%872.png)

### Blog

![Blog](%E5%9B%BE%E7%89%873.png)

### Article

![Article](%E5%9B%BE%E7%89%8711.png)

### Video playback

![Video playback](%E5%9B%BE%E7%89%874.png)

### Product details

![Product details](%E5%9B%BE%E7%89%875.png)

### Comments

![Comments](%E5%9B%BE%E7%89%8712.png)

### Chat demo

![Chat demo](%E5%9B%BE%E7%89%876.png)

### Shopping cart

![Shopping cart](%E5%9B%BE%E7%89%877.png)

### Order management

![Order management](%E5%9B%BE%E7%89%8713.png)

### Video administration

![Video administration](%E5%9B%BE%E7%89%8710.png)

### Article administration

![Article administration](%E5%9B%BE%E7%89%879.png)

</details>

## Local module integration path

```bash
mvn -version
mvn verify
```

Prepare a dedicated test MariaDB and Redis first; the blog messaging demo also uses RabbitMQ. [main settings](main/src/main/resources/application.properties), [video settings](video/src/main/resources/application.properties) and [shop settings](shop/src/main/resources/application.properties) contain connection properties such as `spring.datasource.druid.*`. Replace those locally with settings for your own isolated services. If the required schema is not known, never connect to a historical business database just to see if it works.

The checked-in default ports are main (8080), video (8081), shop (8082). Start each module's Spring Boot main class in an IDE, wait for successful startup logs, and then visit its local port. Check the blog home and article views first, use a small video you own for the video module, and validate cart/order behavior before considering a separate payment sandbox. Each module should respond and connect to its configured services; those flows were not executed here.

For Java class-version or dependency errors, compare the parent POM's compilation target with runtime requirements. For a port conflict, change the local `server.port` and check inter-module links accordingly.

## Credits and license

Inspired by [简而美的个人博客系统](https://gitee.com/dreamchasers/myblog).

See [LICENSE](LICENSE) for AGPL-3.0 or later. The original 2023 copyright notice remains in the [Chinese README](README.md). Network deployment of modified versions must comply with the applicable license terms.

