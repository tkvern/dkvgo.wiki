# dkvgo 更新部署流程

## 服务器说明

192.168.10.100 调度和管理

192.168.10.101 ~ 192.168.10.105 拼接服务器



## 拼接调度程序部署

以下操作都在192.168.10.100上执行



1. 获取dkvgo最新代码

   ```shell
   cd /home/visiondk/go/dkvgo
   git clone git@git.corp.visiondk.com:warrior/dkvgo.git
   ```

2. 编译

   ```shell
   cd /home/visiondk/go/dkvgo
   git pull origin master
   make/make sched/make workerd
   ```

3. 如果更新了workerd同步编译后的二进制文件到各台拼接机器并重启(没有任务运行时执行)

   ```shell
   sudo su -
   cd /root/ansible
   ansbile-playbook visiondk.yml --tag=sync_dkvworker
   ```

   > workerd参数说明：
   >
   > ​	-r  连接不上时最大重试次数, 默认是0， 表示一直尝试
   >
   > ​	-w 最大重试间隔时间， 时间秒，默认是90
   >
   > ​	-s 调度器的监听地址, 默认是":9876"
   >
   > 如果要修改workerd的启动参数, 修改配置文件/root/ansible/resources/etc/supervisor/conf.d/dkvworkerd.conf

   workerd的supervisor配置文件同步方式如下:

   ```
   sudo ansible-playbook /root/ansible/supervisor.yml --tag=sync_dkvworkerd_config
   ```

   ​

   ​

   如果更新了sched，重启sched

   ```
   sudo supervisorctl restart dkvsched
   ```

   > 如果要修改sched的启动参数，在 /etc/supervisor/conf.d/dkvsched.conf 中修改command=/home/visiondk/go/bin/sched 参数
   >
   > sched参数说明:
   >
   > ​	-dbType 存储job的数据库类型， 默认mysql 
   >
   > ​	-dsn 数据库配置, 形如  user:password@tcp(host:port)/dbname
   >
   > ​	-l tcp监听地址，用于与worker之间的通信.默认是 ":9876"
   >
   >  	-t HTTP API的监听地址，目前只支持停止正在运行的Job, 默认是"localhost:9999"
   >
   > ​	-s 任务切分数目, 默认是0，表示分片数目由调度程序决定

   ​


## 拼接调度管理UI代码部署

以下操作都在192.168.10.100上执行

1. 获取dkvgo-admin最新代码

  ````
  cd /home/visiondk/go/dkvgo-admin
  git clone git@git.corp.visiondk.com:warrior/dkvgo-admin.git
  ````

2. 编译

   ```shell
   cd /home/visiondk/go/dkvgo-admin
   go build
   ```

3. 重启

   ```shell
   sudo supervisorctl restart dkvadmin
   ```

> dkvadmin的supervisor 配置文件在/etc/supervisor/conf.d/dkvadmin.conf
>
> dkvgo-admin的配置文件在 /home/visiondk/go/src/dkvgo-admin/conf/app.conf 
>
> 注意scheduler.apiaddr的配置， 必须保持和dkvgo中sched的api地址一致



## 拼接程序更新

```
# 把待更新的拼接程序拷贝到/home/visiondk/ansible/resources/visiondk/bin目录下

sudo ansible-playbook /root/ansible/visiondk.yml --tag=sync_visiondk_bin
```

