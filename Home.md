<img width="1437" alt="image" src="https://user-images.githubusercontent.com/20157705/182564530-2c965f5f-407d-4baa-8772-73cb2645901b.png">

# [产品介绍.pdf](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/cube-studio%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf)
# [视频教程](https://space.bilibili.com/2052402241/channel/collectiondetail?sid=3273711&ctype=0)


# 1 、项目简介

* [1.1 、平台简介](https://github.com/data-infra/cube-studio/wiki/项目简介)

* [1.2 、基础组件介绍](https://github.com/data-infra/cube-studio/wiki/基础组件介绍)

* 1.3 、平台架构

  * [1.3.1 、平台架构：云原生基础](https://github.com/data-infra/cube-studio/wiki/平台架构-云原生依赖)

  * [1.3.2 、平台架构：算力与分布式存储](https://github.com/data-infra/cube-studio/wiki/算力与分布式存储)

  * [1.3.3 、平台架构：prometheus/grafana监控体系](https://github.com/data-infra/cube-studio/wiki/prometheus-grafana监控体系)

  * [1.3.4 、平台架构：分布式训练能力+加速](https://github.com/data-infra/cube-studio/wiki/平台架构：分布式训练能力-加速)

  * [1.3.5 、平台架构：在线开发](https://github.com/data-infra/cube-studio/wiki/在线开发)

  * [1.3.6 、平台架构：ML任务流](https://github.com/data-infra/cube-studio/wiki/平台架构-ML任务流)
 
  * [1.3.7 、平台架构：超参搜索](https://github.com/data-infra/cube-studio/wiki/平台架构-超参搜索)

  * [1.3.8 、平台架构：推理服务](https://github.com/data-infra/cube-studio/wiki/平台架构-推理服务)

  * [1.3.9、平台架构：流量代理](https://github.com/data-infra/cube-studio/wiki/cube‐studio中的流量代理)

  * [1.3.10、平台架构：RDMA](https://github.com/data-infra/cube-studio/wiki/rdma)

# 2 、平台部署

* [2.1、安装docker](https://github.com/data-infra/cube-studio/blob/main/install/kubernetes/rancher/install_docker.md)

* [2.1.1 、初始化机器](https://github.com/data-infra/cube-studio/wiki/机器初始化)

* [2.2 、使用rancher自建k8s集群](https://github.com/data-infra/cube-studio/blob/main/install/kubernetes/rancher/readme.md)(可以使用自己的k8s集群)

* [2.3 、平台单机部署](https://github.com/data-infra/cube-studio/wiki/平台单机部署)

* [2.4 、平台多机、多集群、多项目组 部署调度](https://github.com/data-infra/cube-studio/wiki/多机、多集群、多项目组-部署调度)

* [2.5 、gpu机器加入集群](https://github.com/data-infra/cube-studio/wiki/gpu机器加入集群)

* [2.6、nfs分布式存储部署](https://github.com/data-infra/cube-studio/blob/main/install/kubernetes/nfs/NFS%E7%A6%BB%E7%BA%BF%E9%83%A8%E7%BD%B2.md)

* [2.7 、部署harbor私有仓库](https://github.com/data-infra/cube-studio/blob/main/install/kubernetes/harbor/readme.md)

* [2.8、替换平台组件](https://github.com/data-infra/cube-studio/wiki/替换组件)

* [2.9、在 kubesphere 上搭建 cube studio](https://github.com/data-infra/cube-studio/wiki/在-kubesphere-上搭建-cube-studio)

* [2.10、在k3s上搭建cube-studio](https://github.com/data-infra/cube-studio/wiki/在k3s上搭建cube‐studio)

* [2.11、老版本升级方法](https://github.com/data-infra/cube-studio/wiki/版本升级)

* [2.12、离线内网部署](https://github.com/data-infra/cube-studio/wiki/内网离线部署)


# 3、平台使用简介

* [3.1 、新人用户使用指南](https://github.com/data-infra/cube-studio/wiki/新人用户使用指南)

* 3.2 、项目空间
  * [3.2.- 、项目空间](https://github.com/data-infra/cube-studio/wiki/项目空间)
  * [3.2.- 、用户和角色](https://github.com/data-infra/cube-studio/wiki/用户和角色)
  * [3.2.- 、资源配置](https://github.com/data-infra/cube-studio/wiki/资源配置)

* 3.3 、数据资产
  * [3.3.- 、sqllab](https://github.com/data-infra/cube-studio/wiki/sqllab)
  * [3.3.- 、库表](https://github.com/data-infra/cube-studio/wiki/库表)
  * [3.3.- 、指标](https://github.com/data-infra/cube-studio/wiki/指标)
  * [3.3.- 、维表](https://github.com/data-infra/cube-studio/wiki/维表)
  * [3.3.- 、数据集](https://github.com/data-infra/cube-studio/wiki/数据集)
  * [3.3.- 、标注平台](https://github.com/data-infra/cube-studio/wiki/标注平台)


* 3.4 在线开发
  * [3.4.- 、镜像仓库](https://github.com/data-infra/cube-studio/wiki/镜像仓库)
  * [3.4.- 、镜像在线构建和管理](https://github.com/data-infra/cube-studio/wiki/镜像在线构建和管理)
  * [3.4.- 、在线ide](https://github.com/data-infra/cube-studio/wiki/在线开发)
  * [3.4.- 、数据ETL](https://github.com/data-infra/cube-studio/wiki/数据etl)

* 3.5 模型训练
  * [3.5.- 模板使用](https://github.com/data-infra/cube-studio/wiki/任务模板使用)
  * [3.5.- 任务流](https://github.com/data-infra/cube-studio/wiki/任务流)
  * [3.5.- 超参搜索](https://github.com/data-infra/cube-studio/wiki/平台架构-超参搜索)

* 3.6 服务化
  * [3.6.- 内部服务](https://github.com/data-infra/cube-studio/wiki/内部服务)
  * [3.6.- 模型管理与服务](https://github.com/data-infra/cube-studio/wiki/模型管理和服务)
  * [3.6.- ml-推理服务](https://github.com/data-infra/cube-studio/wiki/推理服务‐ml)
  * [3.6.- tfserving-推理服务](https://github.com/data-infra/cube-studio/wiki/tfserving-推理服务)
  * [3.6.- torch-server-推理服务](https://github.com/data-infra/cube-studio/wiki/torch-server-推理服务)
  * [3.6.- triton-推理服务](https://github.com/data-infra/cube-studio/wiki/triton-推理服务)

* 3.7 AIHUB
  * [3.7.- AIHUB](https://github.com/data-infra/cube-studio/wiki/aihub)
  * [3.7.- 数据智能](https://github.com/data-infra/cube-studio/wiki/私有知识库)
  * [3.7.- sdk](https://github.com/data-infra/cube-studio/wiki/sdk)

* 3.8 、模板使用
  * [模板-数据导入导出-datax(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/datax/README.md)
  * [模板-数据导入导出-数据集导入(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/dataset/README.md)
  * [模板-数据导入导出-模型导入(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/model_download/README.md)

  * [模板-数据预处理(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/data-process/README.md)
  
  * [模板-数据处理-hadoop(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/hadoop/README.md)
  * [模板-数据处理-spark(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/spark/README.md)
  * [模板-数据处理-ray(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/ray/README.md)
  * [模板-数据处理-volcanojob(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/volcano/README.md)

  * [模板-特征工程(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/feature-process/README.md)

  * [模板-机器学习框架-ray-sklearn(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/ray_sklearn/README.md)

  * [模板-机器学习算法-random_forest(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/random_forest/README.md)
  * [模板-机器学习算法-lr(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/lr/README.md)
  * [模板-机器学习算法-lightgbm(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/lightgbm/README.md)
  * [模板-机器学习算法-knn(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/knn/README.md)
  * [模板-机器学习算法-kmeans(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/kmeans/README.md)
  * [模板-机器学习算法-nni(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/hyperparameter-search-nni/README.md)
  * [模板-机器学习算法-xgb(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/xgb/README.md)
  * [模板-机器学习算法-gbdt(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/gbdt/README.md)
  * [模板-机器学习算法-decision-tree(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/decision_tree/README.md)
  * [模板-机器学习算法-bayesian(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/bayesian/README.md)
  * [模板-机器学习算法-adaboost(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/adaboost/README.md)
  
  * [模板-深度学习-tfjob(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/tf/README.md)
  * [模板-深度学习-pytorchjob(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/pytorch/README.md)
  * [模板-深度学习-paddle(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/paddle/README.md)
  * [模板-深度学习-mxnet(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/mxnet/README.md)
  * [模板-深度学习-mindspore(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/mindspore/README.md)

  * [模板-深度学习-horovod(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/horovod/README.md)
  * [模板-深度学习-mpi(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/mpi/README.md)
  * [模板-深度学习-colossalai(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/colossalai/README.md)
  * [模板-深度学习-deepspeed(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/deepspeed/README.md)
  * [模板-深度学习-megatron(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/megatron/README.md)

  * [模板-模型处理-model-evaluation(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/model_evaluation/README.md)
  * [模板-模型服务化-model-convert(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/model_convert/README.md)

  * [模板-模型服务化-model-register(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/model_register/README.md)
  * [模板-模型服务化-deploy-service(单机)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/deploy-service/README.md)
  * [模板-模型服务化-model-offline-predict(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/model_offline_predict/README.md)

  * [模板-多媒体类-media-download(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/video-audio/README.md)
  * [模板-多媒体类-video-img(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/video-audio/README.md)
  * [模板-多媒体类-video-audio(分布式)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/video-audio/README.md)
  
  * [模板-大模型-llama2(单机多卡)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/llama2/README.md)
  * [模板-大模型-chatglm2(单机多卡)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/chatglm2/README.md)
  * [模板-大模型-baichuan2(单机多卡)](https://github.com/data-infra/cube-studio/tree/main/job-template/job/baichuan2/README.md)
    
# 4 、管理员操作说明

* [4.1 、注意事项](https://github.com/data-infra/cube-studio/wiki/注意事项)

* [4.2 、管理员操作指南](https://github.com/data-infra/cube-studio/wiki/管理员操作指南)

* [4.3 、自定义配置文件](https://github.com/data-infra/cube-studio/wiki/自定义配置文件)

* [4.4、分布式存储目录使用](https://github.com/data-infra/cube-studio/wiki/分布式存储目录使用)

* [4.5、端口的使用情况](https://github.com/data-infra/cube-studio/wiki/端口的使用情况)

* [4.6、监控看板](https://github.com/data-infra/cube-studio/wiki/监控看板)

# 5、开发


* [5.0、本地启动调试](https://github.com/data-infra/cube-studio/tree/main/install/docker)

* [5.1、代码结构简介](https://github.com/data-infra/cube-studio/wiki/代码结构简介)

* [5.2、数据库结构](https://github.com/data-infra/cube-studio/wiki/数据库结构)

* [5.3、fab后端开发框架](https://github.com/data-infra/cube-studio/wiki/fab后端开发框架)

* [5.4、标准化增删改查接口](https://github.com/data-infra/cube-studio/wiki/标准化增删改查接口)

* [5.5、自定义菜单](https://github.com/data-infra/cube-studio/wiki/自定义菜单)

* [5.6、自定义登录和推送](https://github.com/data-infra/cube-studio/wiki/自定义登录和推送)

* [5.7、sqllab自定义后端数据库类型](https://github.com/data-infra/cube-studio/wiki/sqllab自定义后端数据库类型)

* [5.8、自定义数据ETL编排和调度](https://github.com/data-infra/cube-studio/wiki/自定义数据ETL编排和调度)

* [5.9、自定义任务模板](https://github.com/data-infra/cube-studio/wiki/自定义任务模板)

* [5.10、各组件镜像构建](https://github.com/data-infra/cube-studio/wiki/各组件镜像构建)


 # 其他文件资料

### 视频：  

[产品介绍与演示.mp4](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/video/cube-studio-demonstrate.mp4)  

[操作详解.mov](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/%E6%93%8D%E4%BD%9C%E8%AF%A6%E8%A7%A3.mov)    

[代码结构.mov](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/%E4%BB%A3%E7%A0%81%E7%BB%93%E6%9E%84.mp4)  

[部署初验.mov](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/%E5%95%86%E4%B8%9A%E7%89%88%E9%83%A8%E7%BD%B2%E5%88%9D%E9%AA%8C.mp4)  

### 视频+ppt：

[0-ai训练场景的问题](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/mlops%E6%8C%91%E6%88%98.pptx)

[1-整体架构.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/1-%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84.zip)  

[2-docker.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/2-docker.zip)  

[3-k8s.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/3-k8s.zip)  

[4-基础组件.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/4-%E5%9F%BA%E7%A1%80%E7%BB%84%E4%BB%B6.zip)  

[5-pipeline.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/5-pipeline.zip)  

[6-分布式训练.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/6-%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83.zip)  

[7-服务.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/7-%E6%9C%8D%E5%8A%A1.zip)  

[8-部署和使用.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/8-%E9%83%A8%E7%BD%B2%E5%92%8C%E4%BD%BF%E7%94%A8.zip)  

[9-二次开发.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/9-%E4%BA%8C%E6%AC%A1%E5%BC%80%E5%8F%91.zip)  

[10-私有知识库.zip](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/tutorial/10-%E7%A7%81%E6%9C%89%E7%9F%A5%E8%AF%86%E5%BA%93.zip)  

### 使用word+验收word

[mlops使用文档](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/docs/mlops-%E5%B9%B3%E5%8F%B0%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.docx)
