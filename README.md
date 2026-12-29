# 家庭医生预约平台 · SSM 医院管理系统

[99源码网 · 医院管理系统项目介绍](https://ym.maptoface.com/archives/57510)

原系统以家庭医生服务为主线。居民可以按科室浏览医生，申请签约，再查看个人挂号记录。后台为管理员和医护人员提供独立入口，管理科室、医生、签约申请、挂号和药品。适合在本地跟踪 JSP 表单如何经 Spring MVC 和 MyBatis 写入 MySQL。

> 仅用于隔离环境下的源码学习。旧版登录逻辑直接比较口令，公开版禁用了上传控制器，移除了原始账号和业务数据。请只用虚构数据，不要接入实际医疗业务或对公网开放。

## 原系统运行截图

以下图片来自原工程的运行记录。初始化脚本仅建表，页面中的轮播图、资讯和业务记录不会随安装自动生成。

**首页**　从顶部导航进入科室、新闻和个人服务，首页同时展示轮播内容。

![家庭医生预约平台首页](docs/1.png)

**资讯列表**　左侧切换栏目，右侧显示标题和发布时间。

![资讯栏目和文章列表](docs/2.png)

**用户登录**　居民通过前台登录后查看个人申请与挂号记录。

![用户登录表单](docs/8.png)

**后台导航**　左侧按业务模块组织管理入口，右侧显示所选功能。

![后台管理工作区](docs/16.png)

## 请求流程与源码导航

| 路径 | 职责 |
| --- | --- |
| [WebContent](WebContent) | JSP 页面与静态资源。users 是前台，admin 是后台 |
| [IndexAction](src/com/action/IndexAction.java) | 处理首页、注册、签约和个人挂号请求 |
| [业务层](src/com/service) | 组织查询和写入，调用 DAO |
| [数据访问](src/com/dao) | Mapper 接口，SQL 映射与实体位于 [entity](src/com/entity) |
| [Spring 配置](src/springmvc-servlet.xml) | 数据源、MyBatis 会话工厂、视图解析器 |
| [数据库结构](schema.sql) | 14 张空表，保留原工程字段名 |

签约和挂号对应不同的表。签约申请由 addApply 写入 applys，挂号由 addAsign 写入 asign。调试挂号时，从 [挂号表单](WebContent/users/addAsign.jsp) 跟到 index/addAsign.action。没有用户会话时会跳转登录页，有会话时服务端写入当前用户编号，状态设为“未完成”，保存后重定向到 myAsign.action。若列表为空，先核对会话用户和记录中的 usersid。

## 本地部署

建议使用 JDK 8、Maven 3.8+、Tomcat 9 和 MySQL 8。原工程使用 javax.servlet，Tomcat 10 及以上版本需要另做 Jakarta 迁移。[pom.xml](pom.xml) 按原目录组织 WAR，主要依赖为 Spring MVC 4.3.0.RELEASE、MyBatis 3.1.1、MyBatis-Spring 1.1.1、Connector/J 8.0.15。

### 1. 初始化独立数据库

使用 MySQL 客户端执行下列语句。将 SOURCE 路径改为本机脚本位置。脚本不删除旧表，请使用全新数据库。

~~~sql
CREATE DATABASE ssm_jtysyypt CHARACTER SET utf8;
USE ssm_jtysyypt;
SOURCE D:/demo/family-doctor-ssm/schema.sql;
SHOW TABLES;
~~~

如需进入后台，可在隔离的测试库内创建一次性管理员。执行前替换口令，切勿使用其他系统的密码。

~~~sql
INSERT INTO admin (adminid, username, password, realname)
VALUES ('demo-01', 'local_demo', '请替换为一次性测试口令', '测试管理员');
~~~

### 2. 配置连接并构建

默认连接本机 MySQL 的 ssm_jtysyypt 库。为 Tomcat 进程设置 HOSPITAL_USERNAME 和 HOSPITAL_PASSWORD，使用仅能访问测试库的数据库账号。两者与管理页面账号相互独立。修改主机、端口或库名时，在 Spring 配置中同步修改 JDBC URL 后重新构建。

~~~sh
mvn clean package
~~~

将 target/ssm_jtysyypt.war 放入 Tomcat 的 webapps 目录，启动容器。以下地址假设端口为 8080，且 WAR 未改名。

### 3. 验证部署

1. 打开 [前台首页](http://localhost:8080/ssm_jtysyypt/index/index.action)，检查导航与样式。
2. 从 [后台入口](http://localhost:8080/ssm_jtysyypt/admin/index.jsp) 使用本地测试管理员登录，先建立测试科室和医生。
3. 在前台注册虚构居民，提交签约申请。核对后台审核结果，再提交挂号并检查个人列表。

| 现象 | 检查方法 |
| --- | --- |
| 首页返回 404 | 查看 Tomcat 部署日志，核对 WAR 名称和 .action 后缀 |
| 数据源初始化失败 | 确认启动 Tomcat 的进程已继承两个环境变量，检查用户对测试库的权限 |
| 首页缺图或列表为空 | 原始上传文件与业务数据已移除，先确认表结构和基础数据 |
| 图片上传不可用 | 公开版停用旧上传入口，相关操作不在验证范围内 |

## 实测范围与许可

已用 Maven 编译 79 个 Java 源文件并生成 WAR。未完成 MySQL 导入、Tomcat 页面渲染、签约审批和挂号全流程联调。原系统截图用于说明功能，不能作为本次部署测试结果。

自有代码采用 [MIT 许可](LICENSE)。原作者注释及第三方组件的许可声明保留，CKEditor、日期控件及其他第三方素材按各自许可使用。

