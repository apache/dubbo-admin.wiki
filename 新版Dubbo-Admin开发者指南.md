# 后端

## Run in local
> 需要先按照[打包步骤](https://github.com/apache/dubbo-admin/wiki/%E6%96%B0%E7%89%88Dubbo-Admin%E5%BC%80%E5%8F%91%E8%80%85%E6%8C%87%E5%8D%97#%E6%89%93%E5%8C%85)把前端打好包

### Goland(Recommend)

新增一个go build configuration，配置如下：

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/fc00d706-eec0-4112-958b-8dcbc369d2e8" />

### Command

```bash
go run app/dubbo-admin/main.go run -c app/dubbo-admin/dubbo-admin.yaml
```

## Goland import配置
为了统一import的风格，使用goland的开发者可以参照以下说明进行设置：
1. 打开设置，找到Go > Imports

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/35f84e26-0c74-4511-bf29-75729855758a" />

2. Editor > Code Style > Go，勾选如下选项

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/1fbc7ed7-e13f-45a5-b250-1af476a350ae" />

使用其他IDE的开发者可以参考Goland的配置进行自定义。

## Resource的定义和更新
1. 在[api](https://github.com/apache/dubbo-admin/tree/develop/api/mesh/v1alpha1)下定义/更新proto
2. 使用[protoc](https://protobuf.dev/installation/)生成对应的pb.go文件
```bash
# 在项目根目录下执行
protoc -I. --go_out=. --go_opt=module=github.com/apache/dubbo-admin api/mesh/v1alpha1/*.proto
```
3. 在scripts/resourcegen目录下使用[resource-gen](https://github.com/apache/dubbo-admin/blob/develop/tools/resource-gen/main.go)工具来生成相应的resource文件。该工具需要指定包名，根据包下的所有proto文件，生成对应的resource，并存放在指定目录下
```bash
# -output需要替换成你的项目根目录+resource路径
cd scripts/resourcegen
go run ./ -package mesh -output /root/go-projects/dubbo-admin/pkg/core/resource/apis/mesh/v1alpha1/
```

## Error Handle
### Error定义
golang内置的error接口只有一个Error方法，返回一个string类型的错误信息，在admin前端上，时常会把整个错误返回回去，且不带额外的标识，因此我们需要统一[error的定义]()，
```golang
type Error interface {
	Code() ErrorCode
	Message() string
	Error() string
	String() string
}


```
其中Code()返回的是一个错误码的“枚举”，我们在new/wrap一个error时都应该使用这个Error，便于上层处理/展示错误信息
### Error处理
对于一个异常情况，我们需要new一个error时，请使用errors.New()/fmt.ErrorOf()来new一个error。注意，这里的errors不是github.com/pkg/errors，而是golang内置的errors包！
对于三方包抛出来的error，我们都应该使用fmt.ErrorOf("%w", err)或bizerror.Wrap来包装一下，并给其指定一个ErrorCode。
对于我们自己代码抛出来的error，这个时候需要视情况使用fmt.ErrorOf/bizerror.Wrap，一般情况下我们可以打一个错误日志来追踪一下报错路径。
### ErrorCode定义
ErrorCode定义可以宽泛可以精细，大部分情况下我们使用一个宽泛的Error即可。比如Store层面的error，我们可以统一定义一个`StoreError`，在message层面体现出差异。少部分情况下是需要精细一些的，比如前端依赖一个特定的ErrorCode来执行一段逻辑，这时候就需要单独定义一个ErrorCode
# 前端
## Run in local
1. 下载依赖
```bash
yarn install
```
2. 本地启动
```bash
yarn dev
```
3. 访问http://localhost:8881/admin


## 打包
1. 打成dist包
```bash
yarn build
```
2. 整个dist目录复制到app/dubbo-ui下
```bash
cp -r ui-vue3/dist app/dubbo-ui/
```

