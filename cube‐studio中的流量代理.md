
# 流量入口

istio-system命名空间，istio-ingressgateway，80端口

# 流量代理

| 路径 |命名空间 | 服务 |
|----|----|----|
| /   |  infra  | 先代理到kubeflow-dashboard-frontend，再代理到kubeflow-dashboard后端pod|
| /frontend/   |  infra  | kubeflow-dashboard-frontend前端pod |
| /grafana/  | prometheus | grafana|
| /gradio/aihub/$name | aihub | aihub应用 |
| /aihub/$name | aihub | aihub应用 |
| /notebook/jupyter/$name | jupyter | notebook应用 |
| /k8s/dashboard/cluster/ | kube-system | 高权限 k8s dashboard |
| /k8s/dashboard/user1/ | kube-system | 低权限 k8s dashboard |
| /labelstudio/ | kubeflow | labelstudio标注平台 |
