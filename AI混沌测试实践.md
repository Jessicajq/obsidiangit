1、需求提示词：我有个混沌测试需求，发现web平台相关的未知bug，这个平台是关于态势感知业务的平台，有什么比较好的github上的开源项目帮我处理，给我下连接。

![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127111211886.png)


![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127111306533.png)


2、创建项目实践
![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127111425120.png)



3、被测系统安装chaosmesh，这里采用方法1安装。也可参考：[Chaos Mesh - 您在 Kubernetes 上实现系统弹性的混沌工程解决方案 |混沌网格](https://chaos-mesh.org/zh/blog/chaos_mesh_your_chaos_engineering_solution/)
# 方法1：使用 helm 安装

helm repo add chaos-mesh https://charts.chaos-mesh.org

helm install chaos-mesh chaos-mesh/chaos-mesh --namespace chaos-mesh --create-namespace

  

# 方法2：从 GitHub 下载安装

kubectl apply -f https://raw.githubusercontent.com/chaos-mesh/charts/master/gh-pages/chaos-mesh/chaos-mesh-2.5.0.tgz

![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127135149706.png)

# 检查 PodChaos CRD 是否存在

kubectl get crd | grep chaos
# 检查 API 资源
kubectl api-resources --api-group=chaos-mesh.org

# 检查集群中的 chaos-mesh 命名空间

kubectl get ns | grep chaos
![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127135457684.png)

# 如果 Pod 没在运行，查看事件

kubectl describe deployment chaos-mesh-controller-manager -n chaos-mesh
kubectl describe pod -n chaos-mesh -l app.kubernetes.io/component=controller-manager | tail -30
![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127141436377.png)


# 检查 Pod 状态

kubectl get pods -n chaos-mesh
# 查看镜像列表（使用 crictl）
crictl images | grep chaos
# 检查 API 服务
kubectl get svc -n chaos-mesh

![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127142507152.png)


# 测试架构
