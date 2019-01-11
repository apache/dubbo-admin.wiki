* 目前Dubbo主要版本有两个：Dubbo 2.7和Dubbo 2.6
* 两个版本最大的差异，在于配置管理中心。Dubbo 2.6版本所有数据都存在注册中心上，Dubbo 2.7版本分成了注册中心，配置中心，和元数据中心。
* Dubbo Admin对于配置管理的操作，配置方式和Dubbo 2.7的模式一样，详见[Dubbo Admin配置说明](https://github.com/apache/incubator-dubbo-ops/wiki/Dubbo-Admin%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)，并且兼容Dubbo 2.6的版本，这里的“兼容”是指: 
  * 服务级别的配置，都会按照Dubbo 2.7和Dubbo 2.6两种格式分别写入，保证Dubbo 2.6的服务能够正确解析对应的规则
  * 应用级别的配置(包括标签路由)，只会按照Dubbo 2.7的格式写入，因为Dubbo 2.6中没有这个特性  
  * Dubbo Admin只会按照Dubbo 2.7的格式去读取配置，因此所有在Admin上配置规则都可以读到，但是之前在注册中心上遗留的Dubbo 2.6格式的规则，不会展示在Dubbo Admin，也不能在Dubbo Admin上进行操作。  
