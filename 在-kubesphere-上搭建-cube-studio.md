
 ## 搭建 kubesphere 

> 注意：机器最低规格为：8C16G ；kubectl 版本要1.24 ；之前安装过 KS 要提前清理下环境。

* 下载 KubeKey 

  ```shell
  export KKZONE=cn
  curl -sfL https://get-kk.kubesphere.io | VERSION=v2.2.1 sh -
  ```

*  如果机器上之前安装过 KubeSphere 或者 KubeSphere 版本太高 ， 先卸载 KubeSphere，k8s 版本太高有问题，[会导致部分 CRD 不能安装](https://github.com/tencentmusic/cube-studio/issues/47)

  ```shell
  ./kk delete cluster
  ```

* 清理 kubeconfig，不然会导致其他 node 节点 无法使用 kubectl

  ```shell
  rm -rf  /root/.kube/config
  ```

*  安装 1.20 版本的 k8s

  ```
  ./kk create cluster --with-kubernetes v1.20.10  --with-kubesphere v3.3.0
  ```

详细安装步骤可以参考 KubeSphere [官方文档](https://kubesphere.io/zh/docs/v3.3/quick-start/all-in-one-on-linux/)

## 部署 cube-studio

1. 下载 cube-studio 源码

   ```shell
   git clone https://github.com/tencentmusic/cube-studio.git
   ```

2. 安装

   将k8s集群的 kubeconfig 文件复制到 install/kubernetes/config 文件中，然后执行如下命令，其中xx.xx.xx.xx为机器内网的ip

   ```shell
   cp $HOME/.kube/config install/kubernetes/config
   
   # 在k8s worker机器上执行
   sh start.sh xx.xx.xx.xx
   
   ```
   
* PV 与 PVC 未绑定

`kubectl get pv infra-mysql-pv`  查看PV状态，如果未绑定添加 `storageClassName: local`等字段

`kubectl edit pv infra-mysql-pv`

```yaml
claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    name: infra-mysql-pvc
    namespace: infra
storageClassName: local
```

### 使用 GPU

* [安装 nvidia 驱动](https://wangjunjian.com/gpu/2020/11/03/install-nvidia-gpu-driver-on-ubuntu.html)
* [安装 nvidia-docker2](https://wangjunjian.com/docker/2020/10/18/install-nvidia-docker2-on-ubuntu.html)
* [Ubuntu18.04安装nvidia-docker2](https://www.cnblogs.com/l-hh/p/13451639.html)

打标签

```
kubectl label node worker-1 gpu=true gpu-type=V100 --overwrite
```



### 安装 Harbor 并配置证书

[Harbor在线安装：3分钟体验Harbor!](https://mp.weixin.qq.com/s/oj-C8ioIRfj9uYMDsDsA1w)

[How to install and use VMware Harbor private registry with Kubernetes](https://blog.inkubate.io/how-to-use-harbor-private-registry-with-kubernetes/)

[Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)



在 部署好的 Harbor 中添加 HTTPS 证书配置

[harbor镜像仓库-https访问的证书配置](https://zhuanlan.zhihu.com/p/234918875)

[x509: cannot validate certificate for 10.30.0.163 because it doesn't contain any IP SANs](https://blog.csdn.net/min19900718/article/details/87920254)

最后 Docker login $harborIP，就可以 docker pull 拉取服务。

