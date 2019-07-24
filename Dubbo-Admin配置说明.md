[English Version](https://github.com/apache/incubator-dubbo-ops/wiki/Dubbo-Admin-configuration)    
`application.properties`配置项说明    
* admin.config-center
  * 推荐使用，配置中心地址，比如`admin.config-center="zookeeper://127.0.0.1:2181"`
  * 需要在配置中心中，配置注册中心和元数据中心地址配置格式如下：
  * zookeeper
    * path: `/dubbo/config/dubbo/dubbo.properties`
    * content: 
      ```properties
      dubbo.registry.address=zookeeper://127.0.0.1:2181
      dubbo.metadata-report.address=zookeeper://127.0.0.1:2181
      ```
* admin.registry.address 
  * 不推荐使用，老版本的配置中心地址，比如：`admin.registry.address="zookeeper://127.0.0.1:2181"`
  * 如使用该配置，Dubbo Admin会将其作为注册中心和配置中心使用，元数据中心将无法使用，会影响服务测试等功能。