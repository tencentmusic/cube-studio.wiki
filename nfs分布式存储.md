
### 在线安装(所有节点)
ubuntu
```shell
apt update
apt install nfs-kernel-server
apt install nfs-common
```
centos
```shell
yum install nfs-utils

```
### centos安装rpm包(所有节点)

```shell
wget https://docker-76009.sz.gfp.tencent-cloud.com/github/cube-studio/deploy/nfs/nfsrpm.tar.gz
tar -zxvf nfsrpm.tar.gz
cd nfs
rpm -ivh *.rpm --force --nodeps
```

### nfs server配置

```shell

# 修改配置文件，增加下面这一行数据，指定的ip地址为客户端的地址
# /data2/k8s 代表nfs server本地存储目录
echo "/data2/k8s *(rw,no_root_squash,async)" >> /etc/exports

# 加载配置文件
exportfs -arv
systemctl enable rpcbind.service 
systemctl enable nfs-server.service
systemctl start rpcbind.service
systemctl start nfs-server.service

#验证
[root@nfs ~]# showmount -e localhost
Export list for localhost:
/data2/k8s                     *
```

### nfs client配置

```shell
#查看nfs server 信息

[root@node02 ~]# showmount -e 172.16.101.13
Export list for 172.16.101.13:
/data2/k8s      *

#添加一行
echo "172.16.101.13:/data2/k8s  /data/k8s   nfs   defaults  0  0" >> /etc/fstab
#保存退出

mount -a 

# 或者使用命令行

mount -t nfs 172.16.101.13:/data2/k8s /data2/k8s

#验证
df -h /data/k8s


#输出 表示挂载成功
[root@node02 ~]# df -h /data/k8s
Filesystem                Size  Used Avail Use% Mounted on
172.16.101.13:/data2/k8s  3.5T  626M  3.5T   1% /data/k8s

```

