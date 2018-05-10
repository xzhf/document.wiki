## can not run elasticsearch as root
    1. 默认不允许root用户运行，新建用户  
    新建用户：useradd xxx  
    创建密码：passwd xxx（输入提示框中输入密码）  
    授权：chown -R xxx $ES_HOME  
    2. 修改默认参数  
    启动时加上参数：$ES_HOME/bin/elasticsearch -Des.insecure.allow.root=true 
    修改启动脚本：加上ES_JAVA_OPTS属性 ES_JAVA_OPTS="-Des.insecure.allow.root=true"
## 指定jdk
    原有jdk，另装jdk8，解压jdk压缩包后，在程序启动脚本$ES_HOME/bin/elasticsearch，添加如下内容：  
    export JAVA_HOME=[jdk path]  
    export PATH=$JAVA_HOME/bin:$PATH
## 设置允许远程访问
    修改$ES_HOME/config/elasticsearch.yml，将network.host的注释，将它的值改成0.0.0.0（允许所有ip访问），然后重新启动
# max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]
    切换到root用户，vi /etc/security/limits.conf 添加类似如下内容:  
    * soft nofile 65536  
    * hard nofile 131072  
    * soft nproc 2048  
    * hard nproc 4096  
## max number of threads [1024] for user [xxx] is too low, increase to at least [2048]
    切换到root用户，vi /etc/security/limits.d/90-nproc.conf 修改配置文件  
    * soft nproc 1024  
    #修改为  
    * soft nproc 2048
## system call filters failed to install; check the logs and fix your configuration or disable system call filters at your own risk
    在$ES_HOME/config/elasticsearch.yml中配置bootstrap.system_call_filter为false，注意要在Memory下面:  
    bootstrap.memory_lock: false  
    bootstrap.system_call_filter: false  