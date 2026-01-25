# 整体架构
<img alt="image" src="https://github.com/user-attachments/assets/164949b4-93ec-4b41-bba1-3247681a292d" />

* Domain Model：Dubbo的领域模型，分为Application（应用），Service（服务），Instance（实例）以及ConditionRule等流量规则。
* Console，符合Gin标准的web handler和service
* Manager：从上层来看：屏蔽数据存储层的差异，提供统一的CURD接口；对下层：读写分离，可以对多个store进行路由
* Cache: 具有业务属性的缓存。
* Discovery：数据源的一部分，定位为RPC服务发现组件（即注册中心），可以获取RPC的相关信息，如Zookeeper，Nacos
* Engine：数据源的一部分，定位为实例的运行基础设施，可以获取实例相关的运行信息，如Kubernetes，Docker
* Store：key-value类型的数据存储，为每种Domain Model提供持久化的能力
* Indexer：索引，为上层提供不同资源的索引

# 领域模型

## 领域模型定义
在Dubbo Admin中，所有的领域模型均由proto来定义，经过一层包装后就成为了一种[`Resource`](https://github.com/apache/dubbo-admin/blob/develop/pkg/core/resource/model/resource.go)， Dubbo Admin中定义的`Resource`是符合Kubernetes Object标准的。
以Instance为例，我们使用proto定义instance，然后使用[resourcegen](https://github.com/apache/dubbo-admin/tree/develop/scripts/resourcegen)将Instance作为spec嵌入到InstanceResource中：
<img width="720" height="550" alt="image" src="https://github.com/user-attachments/assets/4ab95a4f-73c6-44e3-9bae-8a085813f706" />
<img width="720" height="405" alt="image" src="https://github.com/user-attachments/assets/b0e4bfa5-5bf5-4ef4-9822-13869b4bd001" />

> PS: 如何使用工具来更新/新增领域模型请看[开发者指南](https://github.com/apache/dubbo-admin/wiki/%E6%96%B0%E7%89%88Dubbo-Admin%E5%BC%80%E5%8F%91%E8%80%85%E6%8C%87%E5%8D%97#resource%E7%9A%84%E5%AE%9A%E4%B9%89%E5%92%8C%E6%9B%B4%E6%96%B0)

## 关键领域模型
<img width="800" height="640" alt="image" src="https://github.com/user-attachments/assets/af1f6c07-fa0b-4f3a-b6a9-15eec71482f2" />

Dubbo 的关键领域模型如上图所示，核心是Application(应用)，Instance(实例)，Service(服务)。此外，路由规则也在流量治理中发挥重要的作用。

## 原子资源和组合资源

Dubbo Admin中的`Resource`从业务属性上来可以划分为原子资源和组合资源。原子资源对应的是discovery/engine侧watch到的资源，这些资源能够映射到Dubbo Admin中的某个领域模型的部分属性，比如[RuntimeInstance](https://github.com/apache/dubbo-admin/blob/develop/api/mesh/v1alpha1/rpc_instance.proto);而组合资源则是由多个原子资源的属性组合而来，比如[Instance](https://github.com/apache/dubbo-admin/blob/develop/api/mesh/v1alpha1/instance.proto)就是由[RPCInstance](https://github.com/apache/dubbo-admin/blob/develop/api/mesh/v1alpha1/rpc_instance.proto)和[RuntimeInstance](https://github.com/apache/dubbo-admin/blob/develop/api/mesh/v1alpha1/rpc_instance.proto)组合而来。

对于admin控制台前端来说，大部分情况下一个页面都是映射到组合资源的，因此查询时如何查出来组合资源就自然分为两种方式：
1. 在查询时，根据一个key查询多个原子资源，然后再合并为组合资源，返回给前端。这种方式的优点是组合资源不占用存储，缺点也显而易见，查询时会相当复杂。
2. 在原子资源落库后，通过EventBus来异步（这里的异步指的是和查询流程异步）更新组合资源，前端查询时直接查组合资源即可。这种方式就是查询的时候会非常简洁，效率也很高，缺点就是异步事件流是一环套一环的，数据之间的级联更新往往debug困难。
考虑到用户体验，目前admin的【原子资源合并为组合资源】的绝大部分场景采用的还是第二种方案。开发者们在面对组合资源时，先考虑查询时是否复杂，如果查询复杂，则采用异步的方案，如果在查询的过程中合并比较简单，则可以考虑第一种方案。

## 资源的更新链路
### For zookeeper
图例：
<img alt="PixPin_2026-01-25_17-53-48" src="https://github.com/user-attachments/assets/f3a6f09c-6196-4ec1-9b9e-f881f7c791b8" />

路由规则的异步更新链路：
<img alt="PixPin_2026-01-25_17-54-25" src="https://github.com/user-attachments/assets/a32d0041-2e54-4570-94b8-d5647dfd53ff" />

metadata的异步更新链路：
<img alt="PixPin_2026-01-25_17-54-44" src="https://github.com/user-attachments/assets/55377b09-3feb-4620-9050-ba79817bd479" />

rpc instance的异步更新链路：
<img alt="PixPin_2026-01-25_17-55-00" src="https://github.com/user-attachments/assets/d59c0d16-fed8-4a59-bc4e-d147e3aea96b" />


# 核心模块
Dubbo Admin中的模块通过[Component](https://github.com/apache/dubbo-admin/blob/develop/pkg/core/runtime/component.go)来进行定义，Component定义了一个标准模块需要有的属性和方法，一旦有了这些属性和方法，通过`runtime.RegisterComponent`就能够将Component注册到runtime中，从而在启动时能够以标准的运行方式在一个单独的协程中运行。

Admin的核心模块包括如下几部分：EventBus，Store，Discovery，Engine。
- EventBus：事件中转站。Admin中最常用的场景是当AResource发生变化时，发送一个AResource更新的事件，BResource需要根据AResource的更新进行联动更新。
- Store: 持久化层。对Resource进行CURD操作。
- Discovery：对注册中心（如zookeeper， nacos等）进行封装，监听注册中心的变化，将注册中心的事件转化成admin的领域模型，并持久化到store中。
- Engine：对运行引擎（kubernetes， docker compose等）进行封装，监听运行引擎的变化，将运行引擎的事件转化成admin的领域模型，并持久化到store中。
- Console：与前端控制台打交道的web层，可细分为handler和service。

## List-Watch机制
Discovery 和 Engine从本质上来说其实都是一个list-watch模型。不同的是，Discovery watch的数据源一般是注册中心如zk，nacos等，而Engine watch的一般是应用运行引擎如kubernetes，docker compose， vm等。kubernetes中提供了[client-go](https://github.com/kubernetes/client-go)来抽象并实现了list watch这个机制：
<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/5eab35d8-2e51-4b65-b594-f6c3fb2bb64f" />

* Reflector： ListWatch k8s apiserver，监听指定类型的变更事件，将变更信息push 到 Delta FIFO队列中
* Informer： 从 Delta FIFO 读出事件，调用Indexer，完成持久化，并分发事件
* Indexer：内存索引&存储代理，依托KeyFunc维护索引，调用store的方法后需要更新索引
* Store: 存储层，key-value类型的存储结构，client-go中已有memory实现

我们可以将admin中的一些组件映射到上面这张图，Indexer和Store和上图中的组件的定位一模一样，从接口上来说，基本可以复用。而Discovery和Engine从定位上则包含了Reflector，Queue，Informer这几个组件，即包含了从指定数据源进行ListWatch，队列缓冲，事件分发，再调用Indexer完成持久化这一过程。因此Discovery和Engine的大框架就完全复用client-go中的Infomer。
<img alt="image" src="https://github.com/user-attachments/assets/7c3cda1d-6ce9-4013-8eb0-3d3312a80e28" />

