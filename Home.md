## 需求文档

端到端推荐，训练+serving，一键部署

支持从Hive全量导入item profile和user profile

对外暴露的Rpc接口：Profile增删改查、UserEvent通知、GetRecItem

数据持久化和模型回溯能力：Profile、UserEvent、DispatchLog、FeatureLog

刻钟级实时训练：UserEvent join Featurelog

持续搜参能力：UserEvent join 超参数 (商业化功能)

基础召回：Bayes、CF、DSSM、Item2Vec

基础粗排精排重排

模型管理后台：修改模型定义重跑指定时间段，搜参可视化 (商业化功能)

数据后台：Top下发，标签多样性，策略占比，排序AUC (商业化功能)

运营后台：强查，加热，封禁 (商业化功能)

V1.0不支持策略和排序定制化 



## 设计文档

Co-Design

两大服务：推荐服务，模型训练服务

K8S编排调度

