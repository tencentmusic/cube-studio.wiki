# 拖拉拽的pipeline编排

cube使用argo作为任务流workflow，为了能降低用户的学习成本，开发了一套拖拉拽的任务流拖拉拽的编排能力。并且在其中加入了很多分布式的任务模板。基本上的分布式框架都可以得到解决。各类的分布式框架在分布式任务加速中也有介绍。

<img width="1680" alt="pipeline" src="https://github.com/tencentmusic/cube-studio/assets/20157705/3df3012d-9edd-4282-984a-91a6ed454461">

# 模板变量

有些任务希望在任务实例运行时在产生某些变量的值，目前平台支持一下模板变量
```
creator=pipeline.created_by.username                字符串：pipeline的创建者
datetime=datetime,                                  包 
runner=g.user.username                              字符串：实例的运行者
uuid = uuid                                         包
pipeline_id=pipeline.id                             字符串
pipeline_name=pipeline.name                         字符串： pipeline的名称
cluster_name=pipeline.project.cluster['NAME']       字符串，当前所属k8s集群
execution_date=eta.strftime('%Y-%m-%d %H:%M:%S')    字符串， 实例的周期时间
```
使用实例
```
{{uuid.uuid4().hex[:4]}}
{{datetime.datetime.now().strftime("%Y%m%d-%H%M%S.%f")}}
{{pipeline_id}}
{{pipeline_name}}
{{cluster_name}}
{{runner}}
{{execution_date}}
```

# 单个task调试

通过notebook我们可以进行代码的编辑，通过镜像调试，我们可以构建自己的镜像。然后就可以编排pipeline了。pipeline运行前需要独立运行调试单个task，所以cube添加单task独立调试的功能。

![image](https://user-images.githubusercontent.com/20157705/186420677-e55d24ac-d6ec-4f2b-865c-6fedbdd3c7c8.png)

每个task都可以独立的debug和独立的运行。这样就不用每次都运行整体pipelie才能进行调试。并且对于分布式任务的task，cube在模板中借用stern实现了多个容器log聚合查看。这样就不用每个worker的日志都单独去看了。

![在这里插入图片描述](https://img-blog.csdnimg.cn/f2c0876e35a1486a8e405ac91814cb2e.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6IW-6K6v5pWw5o2u5p625p6E5biI,size_20,color_FFFFFF,t_70,g_se,x_16)

单个任务为分布式任务：

往往某个任务需要是分布式任务，所以需要启动分布式任务，云原生分布式任务需要k8s 对应的operator。分布式算法的模板的实现方法，主要在模板中实现launcher，创建对应分布式任务的job yaml，提交到k8s，对应的job operator创建每个worker的pod和service，然后运行业务代码。launcher端启动stern组件，监听该分布式任务的所有pod的日志，进行输出，这样就可以在当前任务中查看到所有worker的日志。

![image](https://user-images.githubusercontent.com/20157705/188454744-beacce14-c655-479b-bb22-38983e84e59b.png)


并且每个任务启动后都可以看到相应的资源情况，这样可以边调试边配置资源的申请量，在gpu上也可以及时知道是否还有优化的空间，目前任务的主要瓶颈在哪里。这样能更加直观的确定优化的方向。

![在这里插入图片描述](https://img-blog.csdnimg.cn/fc6f877730614b3390e141c75be1b148.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6IW-6K6v5pWw5o2u5p625p6E5biI,size_20,color_FFFFFF,t_70,g_se,x_16)

# 断点重训/重试/超时

对于某些部分一个任务流运行后，可能在某些任务开始出现偶发性错误，cube提供了，在结束pipeline后，在失败点继续训练的功能，这样就能不用重复训练某些耗时的任务。同时cube也为每个任务提供了重试次数和超时时长的配置。并且提供了任务的实时和离线日志查询两种功能。

<img width="1680" alt="image" src="https://github-production-user-asset-6210df.s3.amazonaws.com/20157705/248540595-f118726b-4708-4037-bea3-afe9d7368844.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20230801%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20230801T075426Z&X-Amz-Expires=300&X-Amz-Signature=43ad31b3358eafe02a177831eb28f2888b496805f23f7ef4dca33148191fe18b&X-Amz-SignedHeaders=host&actor_id=20157705&key_id=0&repo_id=622585943">

<img width="1680" alt="image" src="https://github-production-user-asset-6210df.s3.amazonaws.com/20157705/248540812-7b37ec34-8262-46b2-8502-cfea22870a8f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20230801%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20230801T075504Z&X-Amz-Expires=300&X-Amz-Signature=8236f10840ad26aa87533d9e461ab67c1fa7af9d1f15ecd9ca872f669c29cbbb&X-Amz-SignedHeaders=host&actor_id=20157705&key_id=0&repo_id=622585943">

<img width="1678" alt="image" src="https://github-production-user-asset-6210df.s3.amazonaws.com/20157705/248540998-ec0f9f45-3f7f-43a7-a8f1-ce055e1d2645.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20230801%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20230801T075525Z&X-Amz-Expires=300&X-Amz-Signature=416abef883b3efa260a0426f48ad2ade325564e868d7597b3f1e2d006b22865e&X-Amz-SignedHeaders=host&actor_id=20157705&key_id=0&repo_id=622585943">


# pod运行

pod调度情况，可以最真实的反应每个任务或分布式任务的状态。还有资源使用情况

![image](https://user-images.githubusercontent.com/20157705/179650786-9d6e88d2-640a-4d20-8dca-2eb9095758e8.png)


# 定时调度

任务编排调试好以后，还要进行定时调度。cube支持了定时调度任务的，补录，忽略，重试，依赖，并发限制，过期淘汰等功能，能应对任务堆积，平台故障等可能问题。  

![在这里插入图片描述](https://img-blog.csdnimg.cn/9b091a31cfc34868bc403862666fb61e.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6IW-6K6v5pWw5o2u5p625p6E5biI,size_20,color_FFFFFF,t_70,g_se,x_16)

并且对同一个pipeline，区分对待手动运行和定时调度两种实例。

注意：
 - 定时调度由celery定时任务make_timerun_config进行控制
 - pipeline扩展参数中cronjob_start_time用来控制 历史任务的补录时间起点。（修改pipeline调度类型和crontab会重置cronjob_start_time为当前时间）
 - pipeline参数中需要使用execution_date才能在补录时保留实例时间点状态
 - pipeline的depends_on_past参数控制新的实例运行是否要关注上一次实例是否完成
 - pipeline的expired_limit参数控制过往未调度实例只保留多少个最新实例运行，更久远实例过期。
 - pipeline的max_active_runs参数控制最多同时并行多少个调度实例运行
 - 最大并发周期为全局变量PIPELINE_TASK_CRON_RESOLUTION=10分钟一次


## 定时调度记录

查看路径：训练-定时调度记录

字段说明：执行时间为这个pipeline本次调度该发起的时间点  
状态：comed，为调度配置已经产生。created为调度已经发起。  

操作说明

1、平台会根据pipeline的配置决定是否发起调度。  
2、状态链接中可以看到本地调度发起的workflow的运行情况  
3、日志链接中可以看到本地调度发起的日志  



# 开放式插件

平台自带的任务模板并不一定能完全满足所有需求，除了用户可以使用自定义镜像，自定义命令的方式外。平台将插件的注册功能开放给用户。

![在这里插入图片描述](https://img-blog.csdnimg.cn/1a61163e2751456194f22c78dde30a67.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6IW-6K6v5pWw5o2u5p625p6E5biI,size_20,color_FFFFFF,t_70,g_se,x_16)

这样用户就可以自己定义模板，然后开放给全平台的用户使用。用户只需要自己构建好功能镜像，然后将其他用户使用此镜像需要填写的参数注册进来了就可以了。其中也包含的模板特定功能，例如固定的挂载，固定的环境变量，k8s账号等。
