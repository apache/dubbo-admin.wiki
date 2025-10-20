此处存放历史版本的文档

# Dubbo Admin支持2.7版本功能  

### 数据源对接
* 支持ConfigCenter配置
* 注册中心，配置中心，元数据中心分开
* 兼容老版本的用法

### 元数据
* 服务提供者: IP, PORT, Timeout, Serialization
* 服务消费者: IP, PORT, Application Name
* 从元数据中心获取服务的元数据信息，展示在服务详情中(服务名，方法名，方法名，方法参数，方法返回值)
* 多protocol暴露服务时，在服务详情中展示


### 动态配置规则
* 支持应用维度的动态规则配置
* 一个应用只能有一条应用维度的动态配置
* 一个服务只能有一条服务维度的动态配置
* 动态配置包含不同的参数，有些参数单独作为功能点拆出，每个维度只能有一条相同功能点的规则


### 路由规则
* 支持应用维度的路由规则配置
* 一个应用只有一条应用维度的路由规则
* 一个服务只有一条服务维度的路由规则
* 标签路由  
   * 支持给服务端打上特定的标签，客户端调用的时候，指定标签，服务端会在标签范围内进行路由，具体的配置规则如下   



   ```yaml
   scope: '?' 
   force: false
   runtime: true
   enabled: true
   priority: 1
   key: governance-tagrouter-provider
   tags:
     - name: tag1
       addresses: ["instance ip:20881"] 
     - name: tag2
       addresses: ["instance ip:20880"] 
   ```

### 其他
### 兼容性
* 所有的应用和 Admin 的数据源必须一致
* 升级到2.7以后，老的配置信息还在原来的注册中心上
* 只有2.7的服务可以发布标签路由
#### 配置发布
* 面向Provider的配置： 
  * 应用级别: 找到应用内的任意一个服务，如果是2.7的直接发，2.6的拒绝
  * 服务级别: 2.7的服务直接发，2.6的拒绝
* 面向Consumer的配置 
  * 应用级别: 直接放到应用的Consumer下
  * 服务级别: 遍历服务consumer的版本，2.7的发到配置中心，2.6的按照老的格式发到zk

#### 配置读取
* 2.6版本的服务，从注册中心上读取，2.7版本的服务， 从配置的数据源读取和原来的注册中心读取

# Dubbo admin configuration
## English version
configurations in `application.properties`  
* admin.config-center
  * recommanded, the address of configuration center: `admin.config-center="zookeeper://127.0.0.1:2181`
  * the address of registry center and metadata center need to be configured in configuration center
  * zookeeper  
    * path: `/dubbo/config/dubbo/dubbo.properties`
    * content: 
    ```properties
    dubbo.registry.address=zookeeper://127.0.0.1:2181
    dubbo.metadata-report.address=zookeeper://127.0.0.1:2181
    ```
 * admin.registry.address
   * not recommanded, the address of registry center: `admin.registry.address="zookeeper://127.0.0.1:2181"`
   * if this configuration is applied instead of `dubbo.configcenter`,  both registry and configuration centers will use the above address in Dubbo Admin, in which case the metadata center will not be actived. Thus, some features, like the service test, are not available anymore.

## 中文版
application.properties配置项说明

admin.config-center
推荐使用，配置中心地址，比如admin.config-center="zookeeper://127.0.0.1:2181"
需要在配置中心中，配置注册中心和元数据中心地址配置格式如下：
zookeeper
path: /dubbo/config/dubbo/dubbo.properties
content:
dubbo.registry.address=zookeeper://127.0.0.1:2181
dubbo.metadata-report.address=zookeeper://127.0.0.1:2181
admin.registry.address
不推荐使用，老版本的配置中心地址，比如：admin.registry.address="zookeeper://127.0.0.1:2181"
如使用该配置，Dubbo Admin会将其作为注册中心和配置中心使用，元数据中心将无法使用，会影响服务测试等功能。