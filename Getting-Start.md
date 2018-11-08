## 添加依赖

目前最新版本1.1.0，pom中添加依赖如下：
```
<dependency>
    <groupId>com.greedystar</groupId>
    <artifactId>generator</artifactId>
    <version>1.1.0</version>
</dependency>
```
注：自1.1.0版本起，框架中移除了JDBC驱动的依赖，请用户自行在项目中添加所需的JDBC驱动依赖。
  
## 配置框架
  
### 定义模板文件
  
模板文件是代码生成的基础，框架提供了默认的模板文件，位于 src/main/resources/ftls/ 目录下，默认的模板提供了简易Restful风格代码，用户可根据项目的具体架构自定义模板文件，具体请请参考默认的 ftl 文件和模板文件参数说明（文末贴图）。

####  注意：若需要自定义模板，则需在项目目录的 resources/ftls/ 目录下放置框架所需的所有模板文件，且保证模板文件名与默认一致。
#### 示例如下 ：
![image](https://github.com/GreedyStar/generator/raw/master/screenshots/ftl_examples.jpg)

其中，Mapper.ftl 用于单表关系和一对多关系，Mapper_M2M.ftl为多对多关系。
  
### 配置公共参数

用户需在项目的 resources 目录下创建 generator.yaml 文件，配置代码生成器的公共参数 ，示例如下：

```
db: // since：v1.1.0
  url: jdbc:mysql://localhost:3306/generator-demo
  username: root
  password: 
author: GreedyStar
packageName: com.greedystar.test
path:
  controller: controller
  service: service
  dao: dao
  entity: entity
  mapper: mappers
```

上述配置将会生成如下路径的代码和Mapper文件：
```
com.greedystar.test.controller.UserController.java 
com.greedystar.test.service.UserService.java 
com.greedystar.test.dao.UserDao.java 
com.greedystar.test.entity.User.java 
mappers/UserMapper.xml  
```
框架为用户提供了默认的配置文件，为了保证正确连接数据库并在正确路径下生成代码，建议用户创建 generator.yaml 配置文件，覆盖框架的默认配置。
