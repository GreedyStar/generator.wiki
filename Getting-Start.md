## 添加依赖

目前最新版本1.3.0，建议使用最新版，pom中添加依赖如下：
```
<dependency>
    <groupId>com.greedystar</groupId>
    <artifactId>generator</artifactId>
    <version>1.3.0</version>
</dependency>
```
注：自1.1.0版本起，框架中移除了JDBC驱动的依赖，请用户自行在项目中添加所需的JDBC驱动依赖。
  
## 配置框架

### 配置公共参数

用户需在项目的 resources 目录下创建 generator.yaml 文件，配置代码生成器的公共参数 ，示例如下：

```
db: # v1.1.0 新增
  url: jdbc:mysql://localhost:3306/generator-demo
  username: root
  password: 
author: GreedyStar
packageName: com.greedystar.test
convertor: com.greedystar.test.convertor.CustomConvertor #v1.3.0新增
path:
  controller: controller
  service: service.impl
  interf: service # v1.2.1 新增
  dao: dao
  entity: entity
  mapper: mybatis
```

上述配置将会生成如下路径的代码和Mapper文件：

src/main/java 目录下：
```
com.greedystar.test.controller.UserController.java 
com.greedystar.test.service.UserService.java 
com.greedystar.test.service.impl.UserServiceImpl.java 
com.greedystar.test.dao.UserDao.java 
com.greedystar.test.entity.User.java
```
src/main/resources 目录下：
```
mybatis/UserMapper.xml
```

**特别注意**：
1. path节点下的配置是可选的，例如不配置 controller，则框架不会为用户生成 Controller 层的相关代码。
2. 1.2.1 版本的新配置 interf 表示 Service 接口的包路径，若不配置则表示不使用接口加实现类的代码结构，框架不为用户生成Service接口。
3. 1.3.0 版本的心配置 convertor 用于将JDBC类型转换为Java类型，若不配置则采用默认的DefaultConvertor。

### 自定义模板文件
  
模板文件是代码生成的基础，框架为用户提供了默认的模板文件，位于 jar包 ftls/ 目录下，默认的模板提供了简单的CRUD代码，用户可根据项目的具体架构自定义模板文件，具体请请参考默认的 ftl 文件和模板文件参数说明。

###  注意：

####  若无自定义模板的需求，则无需进行以下操作，框架会使用默认代码模板。

####  若需要自定义模板，则需在项目目录的 resources/ftls/ 目录下放置框架所需的所有模板文件，且保证模板文件名与默认一致。

#### 示例如下 ：
```
└── resources 
    └── ftls 
        ├── Controller.ftl 
        ├── Dao.ftl 
        ├── Entity.ftl 
        ├── Interface.ftl 
        ├── Mapper.ftl 
        ├── Mapper_M2M.ftl
        ├── Service.ftl
```

其中，Mapper.ftl 用于单表关系和一对多关系，Mapper_M2M.ftl为多对多关系。
####  注意：
采用自定义模板时，为了保证工具能够找到FreeMarker中声明的异常类，还需要在你的项目中添加FreeMarker的依赖，版本与工具中使用的一样即可，若不添加上述依赖，在生成代码时会提示找不到FreeMarker的异常类
如下：
```
<dependency>
    <groupId>org.freemarker</groupId>
    <artifactId>freemarker</artifactId>
    <version>2.3.23</version>
</dependency>
```

自1.2.0版起，移除 Mapper_M2M.ftl，后续版本中单表、一对多、多对多关系均使用 Mapper.ftl 模板，请用户尤其注意新版本中代码模板自定义过程。

自1.2.1版起，添加 Interface.ftl，用于支持Service层接口和实现类的代码结构。