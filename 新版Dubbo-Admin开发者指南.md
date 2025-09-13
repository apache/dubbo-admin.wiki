# Console后端

## Run in local
developing......

## Resource的定义和更新
1. 在[api](https://github.com/apache/dubbo-admin/tree/develop/api/mesh/v1alpha1)下定义/更新proto
2. 使用[protoc](https://protobuf.dev/installation/)生成对应的pb.go文件
```bash
# 在项目根目录下执行
protoc -I. --go_out=. --go_opt=module=github.com/apache/dubbo-admin api/mesh/v1alpha1/*.proto
```
3. 使用[resource-gen](https://github.com/apache/dubbo-admin/blob/develop/tools/resource-gen/main.go)工具来生成相应的resource文件。该工具需要指定包名，根据包下的所有proto文件，生成对应的resource，并存放在指定目录下
```bash
# -output需要替换成你的项目根目录+resource路径
go run scripts/resourcegen/gen.go -package mesh -output /root/go-projects/dubbo-admin/pkg/core/resource/apis/mesh/v1alpha1/
```




# Console前端