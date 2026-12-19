# InnoDB Cluster \+ Router + DR一键部署

适用场景：一键搭建InnoDB Cluster \+ Router+DR

使用方法：使用[mysql\_innodb\_cluster\_8\_0\.html](图片和附件/mysql_innodb_cluster_8_0.html)可视化配置之后替换脚本目录中的配置文件，然后执行脚本（见02\-脚本使用手册 章节）

优势：不需要一个一个传输软件包、搭建MySQL节点、建立集群、搭建Router等操作。

适配项目脚本包：mysql\-innodb\-cluster\-deploy\.zip 

![image-20261219162926758](/Users/lt/actionsky/LT/文档中心/图片/image-20261219162926758.png)

- 待确认（可参考表格）

|确认项|确认情况|备注|
|---|---|---|
|1. Router （2台主机IP）和应用部署在一起，前置 VIP / LVS / DNS 实现入口高可用。|||
|2. 软件版本MySQL8\.4\.13 、Shell和Router 为8\.4\.10（原因：当前最新版的shell和router是8\.4\.10）|||
|3. 安装方式：MySQL和Router使用通用二进制包（Generic Binary），Shell使用主机适配的deb或是rpm|||
|4. MySQL 参数lower\_case\_table\_names 默认为1，不区分大小写|||
|5. MySQL和Router目录规划  见下文|||
|6. 主机OS 版本RHEL 8 /9 确认（原因：依赖安装 ）| ||
|7. 依赖安装需要root密码 / 软件包推送和软件安装可以使用普通用户也需要密码 |||
|8. DR为MySQL8\.4\.13 只读节点，自动连接MGR主库同步数据|||
|9. 各个环境的端口MySQL3306\(运行用户mysql\)、Router 6446 \(运行用户mysqlrouter\) |||
|10. 各个环境的集群名称 如 STGCluster、STGRouter; PRODCluster、PRODRouter;|||
|11. 初始化用户信息可以自定义（默认有root和clusteruser）|||
||||

MySQL目录规划 \- 展示（存档）



Router目录规划 - 展示 （存档）



### 端口规划

> MySQL3306、Router 6446 为默认端口

**下表以默认端口为例**（若自定义了服务端口，请按括号内派生规则替换为实际端口，

例如 MySQL 用 `4406` 时对应 `4406 / 44060 / 44062`，

Router 基础端口用 `5446` 时对应 `5446~5449` 与 `7446`）。

(标记为绿色的端口需要放行)

![image-20261219160555893](/Users/lt/actionsky/LT/文档中心/图片/image-20261219160555893.png)

**MySQL 8\.4 默认通信栈是 ****`MYSQL`**（通过 MySQL Shell `dba.createCluster()` 创建 InnoDB Cluster 时，自 8\.0\.27 起默认即为 `MYSQL` 通信栈，见 [Creating an InnoDB Cluster](https://dev.mysql.com/doc/mysql-shell/26.7/en/create-cluster.html)；且 [MySQL 8\.4\.11](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-11.html) 起已将 `group_replication_communication_stack` 标记为弃用。（33061 旧 XCOM 通信栈 已弃用）

## 01\-主机基线

> OS配置需要手动执行，基线 大家可以继续补充～
> 

```Bash
MYSQL_ROOT目录权限，如/data/mysql 需要755
```

### 卸载冲突包

```Bash
# ubuntu
dpkg -l | grep -Ei 'mysql|mariadb'

# centos
rpm -qa | grep -Ei 'mariadb|mysql'
```

### 数据库依赖和时间同步

> `Leap status : Normal`、`System time : 0.000xxx seconds fast/slow` 且 `Stratum` 在 2～4 之间，说明正常。

```Bash
# ubuntu
sudo apt-get install -y libaio1t64 libnuma1 && sudo ln -sf /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1 && sudo ldconfig
sudo apt install -y chrony 
sudo systemctl enable --now chrony 
chronyc sources -v 
chronyc tracking

# centos
sudo dnf install -y libaio numactl-libs ncurses-libs openssl-libs libtirpc xz tar

sudo dnf install -y chrony && sudo systemctl enable --now chronyd && chronyc sources -v && chronyc tracking
```

### 关闭THP

> grep HugePage /proc/meminfo 如果 AnonHugePages \> 0, 说明启用了透明大页。

RHEL 

```Bash
cat /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

# 执行前，看当前所有内核条目的参数
grubby --info=ALL | grep -E 'index|kernel|args'

永久关闭 THP # 执行（需 root）
grubby --update-kernel=ALL --args="transparent_hugepage=never"

# 执行后确认参数已写入每个条目
grubby --info=ALL | grep args
```

Ubuntu

```Bash
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

永久关闭 THP，空格分割
编辑 /etc/default/grub，在 GRUB_CMDLINE_LINUX_DEFAULT 追加 transparent_hugepage=never

执行：
sudo update-grub

如 GRUB_CMDLINE_LINUX_DEFAULT="quiet splash transparent_hugepage=never"
```

### 防火墙与SELiunx

> systemctl stop firewalld  \(是否可以关闭属于待确认项\)  
> 

```Bash
根据服务端口指定
# RHEL / CentOS / Rocky (firewalld) —— MGR / DR 节点：
# MGR 节点与 DR 节点（按需替换 3306 / 33060；如需按网段精细控制可改用 --add-rich-rule）
sudo firewall-cmd --permanent --add-port=3306/tcp --add-port=33060/tcp
sudo firewall-cmd --reload

# Router 节点（使用自动化脚本默认 6446 时 HTTP 端口为 8446；手工 bootstrap 默认为 8443）
sudo firewall-cmd --permanent --add-port=6446-6450/tcp --add-port=8443/tcp --add-port=8446/tcp
sudo firewall-cmd --reload

# 按网段精细放行示例（例如仅允许 10.186.65.0/24 访问 3306）
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.186.65.0/24" port port="3306" protocol="tcp" accept'
sudo firewall-cmd --reload

# 查看已放行端口与完整规则
sudo firewall-cmd --list-ports
sudo firewall-cmd --list-all

# Ubuntu (ufw) —— 按对应角色放行：
# MGR 节点与 DR 节点
sudo ufw allow 3306/tcp
sudo ufw allow 33060/tcp

# Router 节点
sudo ufw allow 6446:6450/tcp
sudo ufw allow 8443/tcp
sudo ufw allow 8446/tcp

# 按网段精细放行示例（例如仅允许 10.186.65.0/24 访问 3306）
sudo ufw allow from 10.186.65.0/24 to any port 3306 proto tcp

# 查看已放行规则（若返回 Status: inactive 表示本机 UFW 未启用）
sudo ufw status numbered

查看
sudo firewall-cmd --list-ports

或是
iptables -L -n --line-numbers
```

```Bash
# 在管控机 / Router / DR 节点测试目标端口是否已放通
nc -zv -w 3 <目标IP> 3306
# 在本机确认服务实际监听端口
sudo ss -lntp | grep -E ':(3306|33060|33062|6446|6447|6448|6449|6450|8443|8446)\b'
```

Ubuntu 没有selinux

```Bash
#查看 getenforce  应该显示 Disabled
sudo setenforce 0 && sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
```

### 时区参考

> 根据需求，自定义
> 

```Bash
sudo timedatectl set-timezone Asia/Shanghai && timedatectl
```

### 服务资源限制

> 每台主机执行
> 

```Bash
# MGR 节点
sudo tee /etc/security/limits.d/99-mysql.conf <<'EOF'
mysql soft nofile 65535
mysql hard nofile 65535
mysql soft nproc 65535
mysql hard nproc 65535
EOF

# Router 节点
sudo tee /etc/security/limits.d/99-mysqlrouter.conf <<'EOF'
mysqlrouter soft nofile 65535
mysqlrouter hard nofile 65535
mysqlrouter soft nproc 65535
mysqlrouter hard nproc 65535
EOF
```

### 关闭swap或是配置为1

关闭

```Bash
sync && echo 1 > /proc/sys/vm/drop_caches
swapoff -a

sed -i.bak -E "\|swap|s|^([^#].*swap.*)|#\1|" /etc/fstab
cat /etc/fstab
```

配置为1

```Bash
sysctl -a|grep swap
cat /proc/sys/vm/swappiness
```

```Bash
以下OS内核参数已配置 vm.swappiness=1
```

### OS内核参数

```Bash
sudo tee /etc/sysctl.d/99-mysql.conf > /dev/null <<'EOF'
# 内存与脏页
vm.swappiness=1
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# 网络连接队列
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 10000 65000

net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 3

# 文件句柄
fs.file-max = 2097152
fs.aio-max-nr = 1048576
EOF
```

生效并校验

```Plain Text
sudo sysctl --system
sysctl -p /etc/sysctl.d/99-mysql.conf
```

### /etc/hosts 映射

```Bash
# 根据实际IP设置
sudo cp -a /etc/hosts /etc/hosts.bak && sudo tee -a /etc/hosts <<'EOF'
10.186.65.29 MGR01
10.186.65.36 MGR02
10.186.65.40 MGR03
10.186.65.48 Router01
EOF
```

## 使用非root用户部署 \(每台主机\)

> 适用不知道root密码的场景，在各个主机上新建临时用户
> 

```Bash
# centos
useradd -m -s /bin/bash admin && echo "admin:123" | chpasswd
usermod -aG wheel admin

# ubuntu
useradd -m -s /bin/bash -g admin admin && echo "admin:123" | chpasswd
```

## 02\-脚本使用手册

所需文件：

[mysql\_innodb\_cluster\_8\_0\.html](图片和附件/mysql_innodb_cluster_8_0.html)

[mysql\-innodb\-cluster\-deploy\.zip](图片和附件/mysql-innodb-cluster-deploy.zip)

- mysql_innodb_cluster_8_0.html文件会生成config\.zip**（环境信息和规划）**，使用下面命令替换到mysql\-innodb\-cluster\-deploy脚本目录中

- mysql\-innodb\-cluster\-deploy/package目录下存放MySQL、Shell、Router软件包（mysql\_packages\.zip）

- 所需清单：mysql\-innodb\-cluster\-deploy\.zip、config\.zip、mysql\_packages\.zip

- 最后使用html中的检查语句，验证搭建是否符合预期。

```Bash
# 1. 解压并赋权
unzip mysql-innodb-cluster-deploy.zip
unzip -o config.zip -d ./mysql-innodb-cluster-deploy/
unzip -o mysql_packages.zip -d ./mysql-innodb-cluster-deploy/packages/
cd mysql-innodb-cluster-deploy

信息展示
./deploy_innodb_cluster.sh --preview-config

搭建并验证 tmpuser SSH 免密与 sudo 权限
./deploy_innodb_cluster.sh --ssh-trust setup

先做只读主机基线巡检
./deploy_innodb_cluster.sh --steps 00_check_and_sync,01_init_host

正式全量部
./deploy_innodb_cluster.sh

部署收尾：精准撤回 tmpuser 免密并删除临时账号复制
**./deploy_innodb_cluster.sh** --ssh-trust revoke --delete-user

# 2. 将 3 个官方安装包放入 packages/ 目录
ls -lh packages/

# 3. 修改统一配置文件（重点修改 MGR_NODES、ROUTER_NODES、各类强密码及按需开关）
vim config/cluster.conf

# 查看全部步骤清单与说明
./deploy_innodb_cluster.sh --list-steps

# 【推荐】先预演查看每一步将要执行的操作与命令（不做任何实际修改）
./deploy_innodb_cluster.sh --dry-run

# 全自动一键部署（依次执行 00 -> 06）
./deploy_innodb_cluster.sh

# 交互式步进部署（每到大步骤暂停等待确认 [y/N]）
./deploy_innodb_cluster.sh --confirm

# 跳过主机初始化，执行其余全部步骤
./deploy_innodb_cluster.sh --skip 01_init_host

# 仅执行单个步骤（例如单独重跑账户初始化或 MGR 建群）
./deploy_innodb_cluster.sh --step 03_init_users
./deploy_innodb_cluster.sh --step 05_setup_mgr

# 仅执行指定的多个步骤
./deploy_innodb_cluster.sh --steps 04_install_mysqlsh,05_setup_mgr
# 断点续跑：从某一步开始向后执行所有剩余步骤
./deploy_innodb_cluster.sh --from 05_setup_mgr

# 断点续跑建群与 Router 部署（无需重装 MySQL）
./deploy_innodb_cluster.sh --steps 05_setup_mgr,06_install_router
```

### 同一台 Router 主机管理多个 MGR 集群

```Bash
新增router服务，只需修改config/cluster.conf文件中的主机信息和安装路径和端口
或是新增一个config/cluster_mgr2.conf

# 修改 cluster_mgr2.conf 中的 4 个关键字段：
#   ROUTER_INSTANCE_NAME="myrouter02"
#   ROUTER_INSTANCE_DIR="/data/mysql-router/myrouter02"
#   ROUTER_BASE_PORT=6456                 
# 对应 6456/6457/6458/6459，避免与 myrouter01 冲突#   
ROUTER_BOOTSTRAP_TARGET="10.186.61.31:3306"
# 同步配置并部署第 2 个 Router 实例（自动生成 mysqlrouter_myrouter02.service）

./deploy_innodb_cluster.sh -c config/cluster_mgr2.conf --steps 00_check_and_sync,06_install_router
```

```Bash
# 仅清理当前配置对应的 Router 实例（会要求输入 YES 确认）
./deploy_innodb_cluster.sh --cleanup router

# 仅清理 MGR 节点上的 MySQL 实例
./deploy_innodb_cluster.sh --cleanup mgr

# 清理全部（先清 Router 再清 MGR）；加 --force 可跳过 YES 确认
./deploy_innodb_cluster.sh --cleanup all
./deploy_innodb_cluster.sh --cleanup all --force
```

核心原则是：**先用旧配置清理错误残留，再修改 **`config/`为正确配置，最后只重跑受影响的步骤（无需整套重装）。

```Bash
以“MySQL Router 目录配错”为例的标准回滚与重配
`在修改配置前，先按当前（错误的）配置清理旧 Router 实例：
./deploy_innodb_cluster.sh --cleanup router
`仅同步配置并重跑 Step 06（不影响已建好的 MGR 集群）：
./deploy_innodb_cluster.sh --steps 00_check_and_sync,06_install_router
```

### 各步骤出错后的精准回滚与重配速查表

| 出错步骤                     | 常见配置错误                                          | 回滚操作                                                     | 重配与续跑命令                                               |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Step 00 (00_check_and_sync)  | 节点 IP、安装包名、远端目录配错                       | 无需清理（如改了 REMOTE_WORK_DIR 可删旧远端目录）            | 改 config/cluster.conf 后重跑 --step 00_check_and_sync       |
| Step 01 (01_init_host)       | 主机基线巡检项不合规                                  | 脚本为只读巡检，无需回滚                                     | 按提示手工调整主机后重跑 --step 01_init_host                 |
| Step 02 (02_install_mysql)   | 端口、数据/日志目录、lower_case_table_names、内存配错 | 先执行 ./deploy_innodb_cluster.sh --cleanup mgr（按旧配置停服务并删实例目录） | 改 config/cluster.conf 后重跑 --steps 00_check_and_sync,02_install_mysql（或 --from 02_install_mysql） |
| Step 03 (03_init_users)      | 账户密码、来源网段、漏启某类用户                      | 无需清理（脚本幂等且全程 sql_log_bin=0）                     | 改 config/users.conf 后重跑 --steps 00_check_and_sync,03_init_users |
| Step 04 (04_install_mysqlsh) | Shell 包格式或路径错误                                | 无需清理（.deb/.rpm 覆盖安装即可）                           | 换包并改 cluster.conf 后重跑 --steps 00_check_and_sync,04_install_mysqlsh |
| Step 05 (05_setup_mgr)       | 集群名配错、防火墙阻断、某节点未入群                  | 若只是网络/防火墙失败，无需清理直接续跑；若要改集群名或彻底重来，在主节点 mysqlsh 执行 dba.getCluster().dissolve({force:true}) 或执行 --cleanup mgr 重装 | 放行端口/改配置后重跑 --steps 00_check_and_sync,05_setup_mgr,06_install_router |
| Step 06 (06_install_router)  | Router 目录、基础端口、运行用户配错                   | 先执行 ./deploy_innodb_cluster.sh --cleanup router           | 改 config/cluster.conf 后重跑 --steps 00_check_and_sync,06_install_router |
| 全套推倒重来                 | 拓扑或核心参数大幅调整                                | ./deploy_innodb_cluster.sh --cleanup all（先清 Router 再清 MGR） | 改完 config/ 后直接执行 ./deploy_innodb_cluster.sh           |

## 03\-DR节点（异步从库）介绍

Async Replication Auto failover

原理是在一条异步复制通道上配置多个可用复制源，当某个复制源不可用时（宕机、复制链路中断），且 slave 的 IO 线程尝试重连无效，自动根据权重选择新的源继续同步。

MySQL 自 **8\.0\.22** 引入异步连接故障转移，**8\.0\.23** 起支持对 Group Replication 托管组（Managed Group）自动感知（详见 [MySQL 官方文档：Asynchronous Connection Failover](https://dev.mysql.com/doc/refman/8.0/en/replication-asynchronous-connection-failover-source.html) 与 [Async Failover Functions](https://dev.mysql.com/doc/refman/9.2/en/replication-functions-async-failover.html)）。其核心由以下 4 部分协同完成：

1. **GTID 自动定位（**`SOURCE_AUTO_POSITION = 1`）

2. **源列表与权重优先级（1–100，数值越大越优先）**

- DR 节点通过两张表维护候选复制源（见 [replication\_asynchronous\_connection\_failover 表说明](https://www.google.com/search?q=https%3A%2F%2Fdev.mysql.com%2Fdoc%2Frefman%2F8.2%2Fen%2Fperformance-schema-replication-asynchronous-connection-failover-table.html)）：

    - `performance_schema.replication_asynchronous_connection_failover`：存放当前所有候选源的 `HOST`、`PORT`、`WEIGHT`、`MANAGED_NAME`。

    - `performance_schema.replication_asynchronous_connection_failover_managed`：存放受托管的 Group Replication 组配置（`group_replication_group_name`、Primary 权重如 `80`、Secondary 权重如 `60`）。

3. **Monitor IO 线程（托管组动态感知）**

- 当配置为 `GroupReplication` 托管模式时，DR 会启动后台 **Monitor IO 线程**，定期查询当前集群成员视图并同步到源列表：

    - **节点扩缩容自动更新**：只需注册任意 1 个 MGR 节点，DR 会自动发现并持续同步其余成员。

    - **被动故障切源**：当前源宕机或断网，IO 线程按 `SOURCE_RETRY_COUNT × SOURCE_CONNECT_RETRY` 重试耗尽后，按权重从高到低依次尝试连接剩余候选源，且优先选择处于集群多数派（Quorum）中的在线成员。

    - **主动切主追随**：即便原主未宕机（如执行计划内 `setPrimaryInstance` 切主），Monitor IO 线程发现新主权重变为 `80`、当前连接的旧主降为 `60` 后，也会**主动断开旧主并自动改连新主**。

4. **重试窗口控制（避免抖动误切与切源过慢）**

- 官方与生产推荐设置 `SOURCE_RETRY_COUNT = 3`、`SOURCE_CONNECT_RETRY = 10`（约 30 秒重试窗口），加上 MGR 选主时间（约 5\~10 秒），通常在 **1 分钟内**自动恢复复制。切忌将重试次数设为 `1`，否则一次轻微网络抖动就会触发无意义的频繁切源。

## 04\-DR 搭建过程

mysql-innodb-cluster-standalone目录中的09_deploy_dr_adminapi.sh 脚本可以一键安装DR

> 思路，使用独立脚本部署MySQL，使用clone 恢复数据，建立主从 (方案1)
>
> 使用`cluster.addReplicaInstance()` 可以一键搭建DR（方案2 更好）

```Bash
# 在 DR 节点测试到全部 MGR 节点的出向连通性
for h in 10.186.65.29 10.186.65.36 10.186.65.40; do
  nc -zv -w 3 $h 3306
done

# 在 MGR 主节点测试到 DR 节点的反向连通性（AdminAPI 健康检查必需）
nc -zv -w 3 <DR_IP> 3306
```

> `skip_replica_start` **`OFF`** 灾备机房无人值守，DR 重启后需自动恢复复制通道

### 4\.1 使用 MySQL Shell AdminAPI 一键搭建DR

MySQL Shell 的 `cluster.addReplicaInstance()` 会自动在底层完成：① 创建专用内部复制账号；② 通过 Clone 插件全量物理初始化 DR 数据；③ 配置 `SOURCE_CONNECTION_AUTO_FAILOVER = 1` 与受托管 MGR 源列表；④ 纳入 `cluster.status()` 统一观测，全程免手工维护通道。

### 第 1 步：在 DR 节点安装同版本 MySQL 8\.4 并初始化管理账号

```Bash
第 1 步：在 DR 节点安装同版本 MySQL 8.4 并初始化管理账号
（注意 my.cnf 去掉 group_replication_* 并设 skip_replica_start = OFF）：
# 1. 在 DR 节点安装同版本 MySQL 8.4
sudo bash 03_install_mysql_8x.sh \
  --pkg /tmp/mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz \
  --port 3306 \
  --ip <DR_IP>

# 2. 在 DR 节点初始化与集群一致的 clusteruser 账号（sql_log_bin=0，不产生脏 GTID）
sudo bash 04_init_mysql_users.sh \
  --port 3306 \
  --root-pwd '<ROOT_PWD>' \
  --cluster-pwd '<CLUSTER_PWD>'
```

### 第 2 步：在 MGR 主节点执行 MySQL Shell 实例校验

```Bash
LC_ALL=C.UTF-8 mysqlsh clusteruser@10.186.65.29:3306 --js
```

进入 `mysql-js>` 交互界面后执行：

```JavaScript
// 1. 校验 DR 实例兼容性（必须返回 status: "ok"）
dba.checkInstanceConfiguration("clusteruser@<DR_IP>:3306")

// 若提示有配置项待补齐，执行自动配置并重启
dba.configureInstance("clusteruser@<DR_IP>:3306", { restart: true })
```

### 第 3 步：将 DR 添加为 Cluster Read Replica（自动开启 Async Failover）

```JavaScript
var cluster = dba.getCluster()

// 首次添加必须使用 clone 全量物理同步，interactionTimeout: 0 避免大库克隆超时断开
cluster.addReplicaInstance("clusteruser@<DR_IP>:3306", {
  label: "dr01",
  replicationSources: "primary",   // 始终追踪当前主库；如主库带宽紧张可改为 "secondary"
  recoveryMethod: "clone",
  interactionTimeout: 0
})

**说明**：replicationSources 还可显式传数组（如 ["10.186.65.29:3306", "10.186.65.36:3306", "10.186.65.40:3306"]）按顺序指定固定优先级；传 "primary" 则由 AdminAPI 自动按 MGR 角色赋予 Primary 更高权重，主库切换后自动追随新主。
```

### 第 4 步：搭建后验收

```JavaScript
// 1. Shell 侧查看 readReplicas 段，确认 dr01 的 role=READ_REPLICA, status=ONLINE
cluster.status({ extended: 1 })
```

在 **DR 节点** 执行 SQL 校验：

```SQL
-- 2. 查看复制线程与源主机（Replica_IO_Running=Yes, Replica_SQL_Running=Yes, Auto_Position=1）
SHOW REPLICA STATUS\G

-- 3. 查看异步故障转移源列表与托管组配置（应自动列出全部 MGR 节点及权重）
SELECT CHANNEL_NAME, HOST, PORT, WEIGHT, MANAGED_NAME
FROM performance_schema.replication_asynchronous_connection_failover;

SELECT * FROM performance_schema.replication_asynchronous_connection_failover_managed;
```

在 **任意 MGR 成员** 检查集群侧 member action（必须 `ENABLED = 1`）：

```SQL
SELECT NAME, EVENT, ENABLED, TYPE
FROM performance_schema.replication_group_member_actions
WHERE NAME = 'mysql_start_failover_channels_if_primary';
```

日常运维

```JavaScript
AdminAPI 通道异常重挂 (AdminAPI 托管模式下优先用此命令修复，勿手工 CHANGE REPLICATION SOURCE)
dba.getCluster().rejoinInstance("<DR_IP>:3306")

临时摘除 DR 节点 (摘除维护后可用 addReplicaInstance 重新挂接)
dba.getCluster().removeInstance("<DR_IP>:3306")
```

### 4\.2 \(可选\)使用原生 SQL 手工搭建DR

如果你不是通过 InnoDB Cluster AdminAPI 管理（例如纯手工 MGR，或对接多个普通主从源），可直接用原生 SQL 配置异步连接自动故障转移。

### 第 1 步：在 MGR 主库创建专用复制账号

```SQL
CREATE USER 'repl_dr'@'%' IDENTIFIED BY 'ReplDr@Prod2026!';
-- REPLICATION SLAVE 用于拉取 binlog；SELECT ON performance_schema.* 供 Monitor IO 线程读取 MGR 成员拓扑
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl_dr'@'%';
GRANT SELECT ON performance_schema.replication_group_members TO 'repl_dr'@'%';
GRANT SELECT ON performance_schema.replication_group_member_stats TO 'repl_dr'@'%';
```

同时记录当前 MGR 的组名（UUID），后续注册托管组要用：

```SQL
SELECT @@global.group_replication_group_name;
-- 示例输出：6f2a1c8e-9b4d-11ef-8a31-0050569a1c01
```

### 第 2 步：在 DR 节点完成全量基线数据初始化（Clone 或逻辑导入）

推荐使用 Clone 插件从 MGR 某个 Secondary 克隆

```SQL
-- 在 DR 节点执行（先确保 clone_valid_donor_list 包含捐赠者地址）
SET GLOBAL clone_valid_donor_list = '10.186.65.36:3306';
CLONE INSTANCE FROM 'clusteruser'@'10.186.65.36':3306 IDENTIFIED BY '<CLUSTER_PWD>';
-- 克隆完成后 DR 会自动重启，并携带完整的 gtid_executed 基线
```

### 第 3 步：在 DR 节点配置异步复制通道并开启 Auto Failover

```SQL
-- 1. 配置通道（通道名可为空 '' 表示默认通道，或自定义如 'dr_channel'）
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = '10.186.65.29',
  SOURCE_PORT = 3306,
  SOURCE_USER = 'repl_dr',
  SOURCE_PASSWORD = 'ReplDr@Prod2026!',
  SOURCE_AUTO_POSITION = 1,
  SOURCE_CONNECTION_AUTO_FAILOVER = 1,
  SOURCE_RETRY_COUNT = 3,
  SOURCE_CONNECT_RETRY = 10,
  GET_SOURCE_PUBLIC_KEY = 1
FOR CHANNEL 'dr_channel';

-- 2. 注册受托管的 MGR 组（只需填任意 1 个 MGR 成员，Monitor IO 会自动拉取其余成员）
-- 语法：asynchronous_connection_failover_add_managed(channel, managed_type, managed_name, host, port, net_ns, primary_weight, secondary_weight)
SELECT asynchronous_connection_failover_add_managed(
  'dr_channel',
  'GroupReplication',
  '6f2a1c8e-9b4d-11ef-8a31-0050569a1c01',
  '10.186.65.29',
  3306,
  '',
  80,
  60
);

查看自动故障转移源列表与实时权重
SELECT CHANNEL_NAME, HOST, PORT, WEIGHT, MANAGED_NAME
FROM performance_schema.replication_asynchronous_connection_failover;

-- （备选）若源不是 MGR 而是普通多台主从，改用静态单源注册函数分别添加不同权重：
-- SELECT asynchronous_connection_failover_add_source('dr_channel', '10.186.65.29', 3306, '', 80);
-- SELECT asynchronous_connection_failover_add_source('dr_channel', '10.186.65.36', 3306, '', 60);

-- 3. 启动复制并持久化强制只读
START REPLICA FOR CHANNEL 'dr_channel';
SET PERSIST super_read_only = ON;

(备用)手工模式移除托管组
SELECT asynchronous_connection_failover_delete_managed('dr_channel', '<group_uuid>');
```

### 第 4 步：验证手工通道状态

```SQL
SHOW REPLICA STATUS FOR CHANNEL 'dr_channel'\G
SELECT * FROM performance_schema.replication_asynchronous_connection_failover;
SELECT * FROM performance_schema.replication_asynchronous_connection_failover_managed;
```

## 主机房全损：DR 应急接管

```SQL
-- 第 1 步（网络层）：先通过 DNS / VIP 摘除原主机房业务流量，防止解只读瞬间双写交叉

-- 第 2 步（在 DR 上执行）：停止复制并解除只读
STOP REPLICA;
RESET REPLICA ALL;
SET GLOBAL super_read_only = OFF;
SET GLOBAL read_only = OFF;

-- 第 4 步（在 DR 上执行）：记录接管基准位点，供后续回切比对
SELECT @@global.gtid_executed;
SELECT @@server_uuid;

// 第 3 步（在 DR 上用 mysqlsh --js 执行）：清理随复制同步过来的旧集群元数据（极易漏掉！）
dba.dropMetadataSchema({ force: true })

// 第 5 步（推荐）：将 DR 提升为单节点 InnoDB Cluster，再重新 bootstrap Router 恢复统一入口
dba.createCluster("prodCluster")
```

### 5\.1  主机房恢复后回切（以 DR 为唯一数据源重建）

```JavaScript
清空原主机房 MGR 节点的 datadir 与 binlog 目录并重新初始化启动。
在 DR 的接管集群中，将原主机房节点以 clone 方式逐个加入：
var cluster = dba.getCluster()
cluster.addInstance("clusteruser@10.186.65.29:3306", { recoveryMethod: "clone" })
cluster.addInstance("clusteruser@10.186.65.36:3306", { recoveryMethod: "clone" })

待三节点全部 ONLINE 后，计划内切主回主机房，并将 DR 重新降级为异步只读副本：
cluster.setPrimaryInstance("10.186.65.29:3306")
cluster.removeInstance("<DR_IP>:3306")
cluster.addReplicaInstance("clusteruser@<DR_IP>:3306", { label: "dr01", replicationSources: "primary" })
```

## 上线前自动切源演练

上线前务必通过**计划内主库切换**验证 DR 能否无人值守自动改连新主：

```JavaScript
// 1. 在 MGR 主节点 MySQL Shell 中将主库切到 MGR02
var cluster = dba.getCluster()
cluster.setPrimaryInstance("10.186.65.36:3306")

-- 2. 在 DR 节点持续观察（通常 10~60 秒内完成切换）
SHOW REPLICA STATUS\G
-- 预期：Source_Host 自动由 10.186.65.29 变为 10.186.65.36
--       Replica_IO_Running = Yes, Replica_SQL_Running = Yes, Seconds_Behind_Source = 0

// 3. 验证通过后切回原主 MGR01，并再次确认 DR 的 Source_Host 切回 10.186.65.29
cluster.setPrimaryInstance("10.186.65.29:3306")
```

日常运维

```SQL
小版本滚动升级顺序 （副本版本绝不允许低于源版本，否则新 binlog 事件会导致复制中断）

先停 DR 复制并升级 DR → 验证追平 → 再升级 Router/Shell → 最后滚动升级 MGR
```

巡检 DR 复制状态

```JavaScript
LC_ALL=C.UTF-8 mysqlsh clusteruser@<DR_IP>:3306 --sql --quiet -e "SHOW REPLICA STATUS\G" \
  | grep -E 'Channel_Name|Source_Host|Replica_IO_Running|Replica_SQL_Running|Seconds_Behind_Source|Auto_Position|Last_.*Error'
```

若正在执行 Clone 重建，监控克隆进度

```Plain Text
SELECT STAGE, STATE, END_TIME FROM performance_schema.clone_progress;
SELECT STATE, ERROR_NO, ERROR_MESSAGE FROM performance_schema.clone_status;
```

## 验证命令

> 端口验证 sudo ss \-lntp \| grep mysql
> 

```SQL
export MYSQL_BIN=/data/mysql/3306/base/bin/mysql
export MGR_PWD='Cluster@ChangeMe2026!'
export MYSQL_CMD="$MYSQL_BIN -h10.186.59.14 -P3306 -uclusteruser"
export ROUTER=10.186.59.15

集群成员与角色（预期：3 行全 ONLINE，1 PRIMARY + 2 SECONDARY）
MYSQL_PWD="$MGR_PWD" $MYSQL_CMD -Nse \
  "SELECT MEMBER_HOST,MEMBER_PORT,MEMBER_STATE,MEMBER_ROLE
   FROM performance_schema.replication_group_members
   ORDER BY MEMBER_ROLE,MEMBER_HOST;"

读写分离（预期：RW 命中 MGR03/read_only=0，RO 命中从库/read_only=1）
MYSQL_PWD="$MGR_PWD" $MYSQL_BIN -h$ROUTER -P6446 -uclusteruser -Nse 'SELECT @@hostname,@@port,@@read_only;'
MYSQL_PWD="$MGR_PWD" $MYSQL_BIN -h$ROUTER -P6447 -uclusteruser -Nse 'SELECT @@hostname,@@port,@@read_only;'

GTID 一致性（预期：三行完全相同）
for ip in 10.186.59.11 10.186.59.12 10.186.59.14; do
  echo -n "$ip: "
  MYSQL_PWD="$MGR_PWD" $MYSQL_BIN -h$ip -P3306 -uclusteruser -Nse 'SELECT @@gtid_executed;'
done


服务状态 / 账号残留
systemctl is-active mysqld_3306.service mysqlrouter_myrouter01.service
id tmpuser    # 预期 no such user

---
SHOW BINARY LOG STATUS\G

SHOW REPLICA STATUS

**SHOW REPLICAS**

CHANGE REPLICATION SOURCE TO

SHOW BINARY LOGS

RESET BINARY LOGS AND GTIDS = reset master

```


