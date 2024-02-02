<img width="1437" alt="image" src="https://user-images.githubusercontent.com/20157705/182564530-2c965f5f-407d-4baa-8772-73cb2645901b.png">

# [0 、视频教程](https://space.bilibili.com/2052402241/channel/seriesdetail?sid=2896015)，[产品介绍](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/cube-studio%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf)


# 1 、项目简介

* [1.1 、平台简介](https://github.com/tencentmusic/cube-studio/wiki/%E9%A1%B9%E7%9B%AE%E7%AE%80%E4%BB%8B)

* [1.1.1、企业版vs开源版](https://github.com/tencentmusic/cube-studio/wiki/%E4%BC%81%E4%B8%9A%E7%89%88vs%E5%BC%80%E6%BA%90%E7%89%88)

* [1.2 、基础组件介绍](https://github.com/tencentmusic/cube-studio/wiki/%E5%9F%BA%E7%A1%80%E7%BB%84%E4%BB%B6%E4%BB%8B%E7%BB%8D)

* 1.3 、平台架构

  * [1.3.1 、平台架构：云原生基础](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84-%E4%BA%91%E5%8E%9F%E7%94%9F%E4%BE%9D%E8%B5%96)

  * [1.3.2 、平台架构：算力与分布式存储](https://github.com/tencentmusic/cube-studio/wiki/%E7%AE%97%E5%8A%9B%E4%B8%8E%E5%88%86%E5%B8%83%E5%BC%8F%E5%AD%98%E5%82%A8)

  * [1.3.3 、平台架构：prometheus/grafana监控体系](https://github.com/tencentmusic/cube-studio/wiki/prometheus-grafana%E7%9B%91%E6%8E%A7%E4%BD%93%E7%B3%BB)

  * [1.3.4 、平台架构：分布式训练能力+加速](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84%EF%BC%9A%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83%E8%83%BD%E5%8A%9B-%E5%8A%A0%E9%80%9F)

  * [1.3.5 、平台架构：在线开发](https://github.com/tencentmusic/cube-studio/wiki/%E5%9C%A8%E7%BA%BF%E5%BC%80%E5%8F%91)

  * [1.3.6 、平台架构：ML任务流](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84-ML%E4%BB%BB%E5%8A%A1%E6%B5%81)
 
  * [1.3.7 、平台架构：超参搜索](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84-%E8%B6%85%E5%8F%82%E6%90%9C%E7%B4%A2)

  * [1.3.8 、平台架构：推理服务](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84-%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1)

  * [1.3.9、平台架构：RDMA](https://github.com/tencentmusic/cube-studio/wiki/rdma)

# 2 、平台部署

* [2.1、安装docker](https://github.com/tencentmusic/cube-studio/blob/master/install/kubernetes/rancher/install_docker.md)

* [2.1.1 、初始化机器](https://github.com/tencentmusic/cube-studio/wiki/%E6%9C%BA%E5%99%A8%E5%88%9D%E5%A7%8B%E5%8C%96)

* [2.2 、使用rancher自建k8s集群](https://github.com/tencentmusic/cube-studio/wiki/%E4%BD%BF%E7%94%A8rancher%E8%87%AA%E5%BB%BAk8s%E9%9B%86%E7%BE%A4)(可以使用自己的k8s集群)

* [2.3 、平台单机部署](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E5%8D%95%E6%9C%BA%E9%83%A8%E7%BD%B2)

* [2.4 、平台多机、多集群、多项目组 部署调度](https://github.com/tencentmusic/cube-studio/wiki/%E5%A4%9A%E6%9C%BA%E3%80%81%E5%A4%9A%E9%9B%86%E7%BE%A4%E3%80%81%E5%A4%9A%E9%A1%B9%E7%9B%AE%E7%BB%84-%E9%83%A8%E7%BD%B2%E8%B0%83%E5%BA%A6)

* [2.5 、gpu机器加入集群](https://github.com/tencentmusic/cube-studio/wiki/gpu%E6%9C%BA%E5%99%A8%E5%8A%A0%E5%85%A5%E9%9B%86%E7%BE%A4)

* [2.6、nfs分布式存储部署](https://github.com/tencentmusic/cube-studio/blob/master/install/kubernetes/nfs/NFS%E7%A6%BB%E7%BA%BF%E9%83%A8%E7%BD%B2.md)

* [2.7 、部署harbor私有仓库](https://github.com/tencentmusic/cube-studio/blob/master/install/kubernetes/harbor/readme.md)

* [2.8、替换平台组件](https://github.com/tencentmusic/cube-studio/wiki/%E6%9B%BF%E6%8D%A2%E7%BB%84%E4%BB%B6)

* [1.9、alluxio分布式存储部署](https://github.com/tencentmusic/cube-studio/wiki/alluxio%E5%88%86%E5%B8%83%E5%BC%8F%E5%AD%98%E5%82%A8%E9%83%A8%E7%BD%B2)

* [2.10、efk ki日志方案](https://github.com/tencentmusic/cube-studio/wiki/efk-ki%E6%97%A5%E5%BF%97%E6%96%B9%E6%A1%88)

* [2.11、在 kubesphere 上搭建 cube studio](https://github.com/tencentmusic/cube-studio/wiki/%E5%9C%A8-kubesphere-%E4%B8%8A%E6%90%AD%E5%BB%BA-cube-studio)

# 3、平台使用简介

* [3.1 、新人用户使用指南](https://github.com/tencentmusic/cube-studio/wiki/%E6%96%B0%E4%BA%BA%E7%94%A8%E6%88%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)

* 3.2 、项目空间
  * [3.2.- 、项目空间](https://github.com/tencentmusic/cube-studio/wiki/%E9%A1%B9%E7%9B%AE%E7%A9%BA%E9%97%B4)
  * [3.2.- 、用户和角色](https://github.com/tencentmusic/cube-studio/wiki/%E7%94%A8%E6%88%B7%E5%92%8C%E8%A7%92%E8%89%B2)
  * [3.2.- 、资源配置](https://github.com/tencentmusic/cube-studio/wiki/%E8%B5%84%E6%BA%90%E9%85%8D%E7%BD%AE)

* 3.3 、数据资产
  * [3.3.- 、sqllab](https://github.com/tencentmusic/cube-studio/wiki/sqllab)
  * [3.3.- 、库表](https://github.com/tencentmusic/cube-studio/wiki/%E5%BA%93%E8%A1%A8)
  * [3.3.- 、指标](https://github.com/tencentmusic/cube-studio/wiki/%E6%8C%87%E6%A0%87)
  * [3.3.- 、维表](https://github.com/tencentmusic/cube-studio/wiki/%E7%BB%B4%E8%A1%A8)
  * [3.3.- 、数据集](https://github.com/tencentmusic/cube-studio/wiki/%E6%95%B0%E6%8D%AE%E9%9B%86)
  * [3.3.- 、标注平台](https://github.com/tencentmusic/cube-studio/wiki/%E6%A0%87%E6%B3%A8%E5%B9%B3%E5%8F%B0)


* 3.4 在线开发
  * [3.4.- 、镜像仓库](https://github.com/tencentmusic/cube-studio/wiki/%E9%95%9C%E5%83%8F%E4%BB%93%E5%BA%93)
  * [3.4.- 、镜像在线构建和管理](https://github.com/tencentmusic/cube-studio/wiki/%E9%95%9C%E5%83%8F%E5%9C%A8%E7%BA%BF%E6%9E%84%E5%BB%BA%E5%92%8C%E7%AE%A1%E7%90%86)
  * [3.4.- 、在线ide](https://github.com/tencentmusic/cube-studio/wiki/%E5%9C%A8%E7%BA%BF%E5%BC%80%E5%8F%91)
  * [3.4.- 、数据ETL](https://github.com/tencentmusic/cube-studio/wiki/%E6%95%B0%E6%8D%AEetl)

* 3.5 模型训练
  * [3.5.- 模板使用](https://github.com/tencentmusic/cube-studio/wiki/%E4%BB%BB%E5%8A%A1%E6%A8%A1%E6%9D%BF%E4%BD%BF%E7%94%A8)
  * [3.5.- 任务流](https://github.com/tencentmusic/cube-studio/wiki/%E4%BB%BB%E5%8A%A1%E6%B5%81)
  * [3.5.- 超参搜索](https://github.com/tencentmusic/cube-studio/wiki/%E5%B9%B3%E5%8F%B0%E6%9E%B6%E6%9E%84-%E8%B6%85%E5%8F%82%E6%90%9C%E7%B4%A2)

* 3.6 服务化
  * [3.6.- 内部服务](https://github.com/tencentmusic/cube-studio/wiki/%E5%86%85%E9%83%A8%E6%9C%8D%E5%8A%A1)
  * [3.6.- 模型服务](https://github.com/tencentmusic/cube-studio/wiki/%E6%A8%A1%E5%9E%8B%E7%AE%A1%E7%90%86%E5%92%8C%E6%9C%8D%E5%8A%A1)
  * [3.6.- ml-推理服务](https://github.com/tencentmusic/cube-studio/wiki/%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1%E2%80%90ml)
  * [3.6.- tfserving-推理服务](https://github.com/tencentmusic/cube-studio/wiki/tfserving-%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1)
  * [3.6.- torch-server-推理服务](https://github.com/tencentmusic/cube-studio/wiki/torch-server-%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1)
  * [3.6.- triton-推理服务](https://github.com/tencentmusic/cube-studio/wiki/triton-%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1)

* 3.7 AIHUB
  * [3.7.- AIHUB](https://github.com/tencentmusic/cube-studio/wiki/aihub)
  * [3.7.- 数据智能](https://github.com/tencentmusic/cube-studio/wiki/%E7%A7%81%E6%9C%89%E7%9F%A5%E8%AF%86%E5%BA%93)
  * [3.7.- sdk](https://github.com/tencentmusic/cube-studio/wiki/sdk)

* 3.8 、模板使用
  * [模板-数据导入导出-datax(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/datax/README.md)
  * [模板-数据导入导出-数据集导入(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/dataset/README.md)
  * [模板-数据导入导出-模型导入(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/model_download/README.md)

  * [模板-数据预处理(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/data-process/README.md)
  
  * [模板-数据处理-hadoop(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/hadoop/README.md)
  * [模板-数据处理-spark(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/spark/README.md)
  * [模板-数据处理-ray(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/ray/README.md)
  * [模板-数据处理-volcanojob(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/volcano/README.md)

  * [模板-特征工程(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/feature-process/README.md)

  * [模板-机器学习框架-ray-sklearn(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/ray_sklearn/README.md)

  * [模板-机器学习算法-random_forest(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/random_forest/README.md)
  * [模板-机器学习算法-lr(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/lr/README.md)
  * [模板-机器学习算法-lightgbm(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/lightgbm/README.md)
  * [模板-机器学习算法-knn(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/knn/README.md)
  * [模板-机器学习算法-kmeans(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/kmeans/README.md)
  * [模板-机器学习算法-nni(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/hyperparameter-search-nni/README.md)
  * [模板-机器学习算法-xgb(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/xgb/README.md)
  * [模板-机器学习算法-gbdt(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/gbdt/README.md)
  * [模板-机器学习算法-decision-tree(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/decision_tree/README.md)
  * [模板-机器学习算法-bayesian(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/bayesian/README.md)
  * [模板-机器学习算法-adaboost(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/adaboost/README.md)
  
  * [模板-深度学习-tfjob(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/tf/README.md)
  * [模板-深度学习-pytorchjob(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/pytorch/README.md)
  * [模板-深度学习-paddle(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/paddle/README.md)
  * [模板-深度学习-mxnet(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/mxnet/README.md)
  * [模板-深度学习-mindspore(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/mindspore/README.md)

  * [模板-深度学习-horovod(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/horovod/README.md)
  * [模板-深度学习-mpi(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/mpi/README.md)
  * [模板-深度学习-colossalai(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/colossalai/README.md)
  * [模板-深度学习-deepspeed(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/deepspeed/README.md)
  * [模板-深度学习-megatron(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/megatron/README.md)

  * [模板-模型处理-model-evaluation(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/model_evaluation/README.md)
  * [模板-模型服务化-model-convert(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/model_convert/README.md)

  * [模板-模型服务化-model-register(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/model_register/README.md)
  * [模板-模型服务化-deploy-service(单机)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/deploy-service/README.md)
  * [模板-模型服务化-model-offline-predict(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/model_offline_predict/README.md)

  * [模板-多媒体类-media-download(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/video-audio/README.md)
  * [模板-多媒体类-video-img(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/video-audio/README.md)
  * [模板-多媒体类-video-audio(分布式)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/video-audio/README.md)
  
  * [模板-大模型-llama2(单机多卡)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/llama2/README.md)
  * [模板-大模型-chatglm2(单机多卡)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/chatglm2/README.md)
  * [模板-大模型-baichuan2(单机多卡)](https://github.com/tencentmusic/cube-studio/tree/master/job-template/job/baichuan2/README.md)
    
# 4 、管理员操作说明

* [4.1 、管理员操作指南](https://github.com/tencentmusic/cube-studio/wiki/%E7%AE%A1%E7%90%86%E5%91%98%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)

* [4.2 、自定义配置文件](https://github.com/tencentmusic/cube-studio/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

* [4.3、运维指南](https://github.com/tencentmusic/cube-studio/wiki/%E8%BF%90%E7%BB%B4%E6%8C%87%E5%8D%97)

# 5、开发

* [5.1、自定义任务模板](https://github.com/tencentmusic/cube-studio/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BB%BB%E5%8A%A1%E6%A8%A1%E6%9D%BF)

 