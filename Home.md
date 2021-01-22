## 需求文档

V1.0

端到端推荐，训练+serving，一键部署

支持从Hive全量导入item profile和user profile

对外暴露的Rpc接口：Profile增删改查、UserEvent通知、GetRecItem

数据持久化和模型回溯能力：Profile、UserEvent、DispatchLog、FeatureLog

刻钟级实时训练：UserEvent join Featurelog

基础召回：Bayes、CF、DSSM、Item2Vec

基础粗排精排重排

https://app.diagrams.net/#W751ea38d3d7f05e7%2F751EA38D3D7F05E7!12114




V2.0

持续搜参能力：UserEvent join 超参数

模型管理后台：修改模型定义重跑指定时间段，搜参可视化

数据后台：Top下发，标签多样性，策略占比，排序AUC

运营后台：强查，加热，封禁 



## 设计文档

Co-Design

两大服务：推荐服务，模型训练服务

K8S编排调度

```### CF Server```

```收到事件通知时保存两份，uid.append(vid)，vid.append(uid)。后台计算线程不停计算sim(uid1, uid2)，sim(vid1, vid2)，尝试更新sim_topk。```

```存储有四部分，uid_seen_list， vid_seen_list，uid_sim_topk，vid_sim_topk。sim_topk需要落盘，seen_list写log即可。```

```实际上的空间消耗是vv数级别，以此来估计使用几天的数据计算，用的越久效果越好。```

```收到事件通知时，进行一个bp，维护emb，具体计算图可以发布。emb落盘。```

更好的方案，直接向cf server发送共现数据，如item-item user-user，因为session server中直接可以获取到
how two deal with co-occurrence data

## Feature Generate DSL

描述型语言
后端可以操作pb，
***

***

***

***
