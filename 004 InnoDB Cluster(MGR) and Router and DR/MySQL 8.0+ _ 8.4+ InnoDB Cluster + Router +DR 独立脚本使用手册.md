# MySQL 8\.0\+ / 8\.4\+ InnoDB Cluster \+ Router \+DR 独立脚本使用手册

Shell 脚本：适配 Linux（RHEL 8/9、CentOS/Rocky/AlmaLinux、Ubuntu 22\.04/24\.04）

适用场景：和一键搭建InnoDB Cluster \+ Router+DR 效果一样

使用方法：根据节点的角色，使用独立脚本逐个完成搭建

优势：搭建MySQL节点、建立集群、搭建Router等操作全部脚本操作。

适配项目脚本包：`mysql-innodb-cluster-standalone.zip`

> 请先完成主机基线配置,以下示例为4台主机（1 Router\+3 MGR）,最少3台（3MGR，Router 部署到MGR节点 ）
> 

---

## 一、脚本总览与推荐执行顺序

### 执行流水线

```Plaintext
01 (可选：主控机搭建 tmpuser SSH 免密)
  -> 02 (各节点只读巡检，按输出提示手工完成所需基线优化)
  -> 03 (各 MGR 节点安装并启动 MySQL 8.0+ / 8.4+)
  -> 04 (各 MGR 节点在 sql_log_bin=0 下初始化账户，保持 GTID 洁净)
  -> 05 (在种子节点或各 MGR 节点安装 MySQL Shell)
  -> 06 (执行一次极简建群，组建 InnoDB Cluster)
  -> 07 (各 Router 节点部署 MySQL Router，同机可按不同端口重复运行)
  -> 01 revoke --delete-user (收尾撤销免密并删除临时账号)
```

> 任意脚本均支持先运行 `bash <脚本名>.sh --help` 查看完整命令行参数。

---

## 环境信息

10\.186\.59\.11 MGR01

10\.186\.59\.12 MGR02

10\.186\.59\.14 MGR03

10\.186\.59\.15 Router01

脚本和安装包路径 /tools/mysql\-innodb\-cluster\-standalone

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YWM5ODlhNWM5NWFkZmEzYTA5NjMwNmE3NjA3Y2ZmMjVfNWU5YmViYTcyNTU0NGI4ODQyM2YyMjRlYjQzM2UyMTRfSUQ6NzcxNjEyMTI0NjYzODk2NzgzNF8xNzk3NjcxMzk4OjE3OTc3NTc3OThfVjM)

## 二、各独立脚本详细使用说明

```Bash
代码示例IP 192.168.1.10,192.168.1.11,192.168.1.12,192.168.1.15

测试IP 10.186.59.11,10.186.59.12,10.186.59.14,10.186.59.15
下文代码块中的 测试IP 可以作为快速验证脚本（需替换为实际IP）
```

### 01\. `01_ssh_trust_manager.sh` — 临时账号 SSH 免密管理

#### 功能说明

- `setup`：在主控机生成专用密钥（默认 `~/.ssh/id_ed25519_mysql_deploy`，不覆盖原有密钥），在目标机创建 `tmpuser`、配置并 `visudo` 校验免密 `sudo`、写入带专属标签的公钥并验证连通性。

- `verify`：逐台验证免密 SSH 登录与 `sudo -n` 权限。

- `revoke`：按专属标签精准清理目标机 `authorized_keys` 与主控机专用密钥；附加 `--delete-user` 可同步删除 `/etc/sudoers.d/tmpuser-mysql-deploy` 与 `tmpuser` 用户。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`setup | verify | revoke`|必填|子命令|
|`--hosts <IP1,IP2,...>`|必填|逗号分隔的目标节点 IP 列表|
|`--user <name>`|`tmpuser`|临时免密用户名|
|`--password <pwd>`|`TmpUser@Deploy2026!`|新建临时用户时的初始密码|
|`--admin-user <name>`|`root`|引导账号（无 `root` 密码时可填 `ubuntu` / `ops` 等 `sudo` 用户）|
|`--admin-key <path>`|空|引导账号私钥（如云主机 `.pem`），留空则走默认密钥或交互输密码|
|`--port <num>`|`22`|SSH 端口|
|`--key-file <path>`|`~/.ssh/id_ed25519_mysql_deploy`|主控机专用私钥路径|
|`--no-sudo`|关闭|不配置免密 `sudo`|
|`--delete-user`|关闭|仅 `revoke` 生效：同时删除 `sudoers` 文件与临时用户|
|`--dry-run`|关闭|预演模式，仅打印计划操作不实际变更|

#### 使用示例

```Bash
# 1. 使用 root 引导搭建免密
bash 01_ssh_trust_manager.sh setup --hosts "192.168.1.10,192.168.1.11,192.168.1.12,192.168.1.15"

# 2. 使用云主机 ubuntu 账号 + .pem 私钥引导搭建
bash 01_ssh_trust_manager.sh setup \
  --hosts "192.168.1.10,192.168.1.11,192.168.1.12,192.168.1.15" \
  --admin-user ubuntu \
  --admin-key ~/.ssh/cloud_ops.pem

# 3. 验证免密与 sudo 权限
bash 01_ssh_trust_manager.sh verify --hosts "192.168.1.10,192.168.1.11,192.168.1.12,192.168.1.15"

# 4. 部署完成后精准撤回并删除临时账号
bash 01_ssh_trust_manager.sh revoke \
  --hosts "192.168.1.10,192.168.1.11,192.168.1.12,192.168.1.15" \
  --delete-user
```

```Bash
每台
bash 01_ssh_trust_manager.sh setup --hosts "10.186.59.11,10.186.59.12,10.186.59.14,10.186.59.15"

bash 01_ssh_trust_manager.sh verify --hosts "10.186.59.11,10.186.59.12,10.186.59.14,10.186.59.15"

部署完成后精准撤回并删除临时账号
bash 01_ssh_trust_manager.sh revoke \
  --hosts "10.186.59.11,10.186.59.12,10.186.59.14,10.186.59.15" \
  --delete-user
```

---

### 02\. `02_host_compliance_check.sh` — 只读主机基线合规巡检

#### 功能说明

严格只读检查（绝不修改宿主机），涵盖主机名、`/etc/hosts` 映射、时区、MySQL 必需动态库、SELinux（RHEL 系）、透明大页 THP、`limits.d` 文件句柄/进程数限制，以及关键 `sysctl` 只读参考值，并输出可直接复制的修复命令。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--hostname <name>`|当前主机名|期望的本机主机名|
|`--hosts-map <IP:HOST,...>`|空|期望写入 `/etc/hosts` 的全集群节点映射|
|`--timezone <tz>`|`Asia/Shanghai`|期望系统时区|
|`--nofile <num>`|`65535`|期望最小文件句柄与进程数上限|
|`--mysql-user <name>`|`mysql`|待检查 `limits` 的 MySQL 用户名|
|`--router-user <name>`|`mysqlrouter`|待检查 `limits` 的 Router 用户名|

#### 使用示例

> 根据/etc/hosts
> 

```Bash
bash 02_host_compliance_check.sh \
  --hostname mgr-node01 \
  --hosts-map "192.168.1.10:mgr-node01,192.168.1.11:mgr-node02,192.168.1.12:mgr-node03,192.168.1.15:mysql-router01" \
  --timezone Asia/Shanghai
```

```Bash
cat /etc/hosts
10.186.59.11 MGR01
10.186.59.12 MGR02
10.186.59.14 MGR03
10.186.59.15 Router01

bash 02_host_compliance_check.sh \
  --hostname mgr-node01 \
  --hosts-map "10.186.59.11:MGR01,10.186.59.12:MGR02,10.186.59.14:MGR03,10.186.59.15:Router01" \
  --timezone Asia/Shanghai
```

#### 🌟分发行版基础依赖与 THP 优化参考（依据 [MySQL 8\.4 官方通用二进制安装文档](https://dev.mysql.com/doc/refman/8.4/en/binary-installation.html)）

- **RHEL / Rocky / AlmaLinux 8 \& 9**：

```Bash
# 1. 官方极简必需依赖（glibc2.28 通用包无需 ncurses-compat-libs）
rpm -q libaio numactl-libs xz tar
sudo dnf install -y libaio numactl-libs xz tar

# 2. 永久关闭 THP（仅限 RHEL/CentOS 系使用 grubby）
sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"
```

- **Ubuntu 22\.04 / 24\.04**：

```Bash
# 1. 必需动态库（Ubuntu 24.04 需补齐 libaio.so.1 软链）
sudo apt-get update && sudo apt-get install -y libaio1t64 libnuma1 xz-utils tar
sudo ln -sf /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
sudo ldconfig

# 2. 永久关闭 THP（切勿在 Ubuntu 使用 grubby，避免改坏 grub.cfg 导致无法开机）
# 编辑 /etc/default/grub，在 GRUB_CMDLINE_LINUX_DEFAULT 追加 transparent_hugepage=never 后执行：
sudo update-grub
```

---

### 03\. `03_install_mysql_8x.sh` — 单机安装 MySQL 8\.0\+ / 8\.4\+

#### 功能说明

- 解压后自动读取真实 `mysqld --version`，动态适配 `8.0.x` 与 `8.4.x` 参数差异（`innodb_redo_log_capacity` vs `innodb_log_file_size`、`replica_*` vs `slave_*`、`binlog_checksum`、`mysql_native_password=ON` vs `default_authentication_plugin`）。

- 仅需指定业务端口 `--port`，自动派生 `mysqlx_port`（如 `4406 -> 44060`）与 `admin_port`（`4406 -> 44062`），天然支持单机多实例。

- 默认目录规划：`/data/mysql/<port>/{base,data,etc,log/{binlog,redolog,relaylog},tmp,backup}`，错误日志与慢日志默认在 `data/` 下。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--pkg <path>`|必填|MySQL 8\.0\+ / 8\.4\+ 通用二进制包路径（`.tar.xz` / `.tar.gz`）|
|`--port <num>`|`3306`|业务监听端口（1024–65535）|
|`--ip <ip>`|自动探测|本机业务 IP（用于 `report_host` 与唯一 `server_id`）|
|`--root-dir <path>`|`/data/mysql`|实例根目录|
|`--user / --group`|`mysql / mysql`|运行系统用户与组|
|`--buffer-pool <size|AUTO>`|`AUTO`|InnoDB 缓冲池，`AUTO` 按宿主机物理内存 60% 计算|
|`--redo-capacity <size>`|`4G`|Redo Log 容量（8\.0\.30\+ 生效）|
|`--max-connections <num>`|`2000`|最大连接数|
|`--lower-case <0|1>`|`1`|`lower_case_table_names`（初始化前生效）|
|`--enable-native-password`|关闭|开启旧认证插件兼容开关|
|`--binlog-dir / --redolog-dir / --relaylog-dir`|`log/binlog` 等|支持相对子路径或 `/` 开头独立盘绝对路径|
|`--error-log-dir / --slow-log-dir`|`data`|错误日志与慢查询日志目录|
|`--server-id 1004` |IP\+端口|会覆盖脚本内默认值|

#### 使用示例

```Bash
# 1. 标准单实例安装（端口 4406）
sudo bash 03_install_mysql_8x.sh \
  --pkg /tmp/mysql-8.4.10-linux-glibc2.28-x86_64.tar.xz \
  --port 4406 \
  --ip 192.168.1.10

# 2. 自定义根目录、固定缓冲池与独立盘 binlog
sudo bash 03_install_mysql_8x.sh \
  --pkg /tmp/mysql-8.0.36-linux-glibc2.28-x86_64.tar.xz \
  --root-dir /mysql \
  --port 4406 \
  --ip 192.168.1.10 \
  --buffer-pool 8G \
  --binlog-dir /mnt/ssd_binlog/4406
```

🌟🌟

```Bash
3个MGR节点分别执行 10.186.59.11、10.186.59.12、10.186.59.14

sudo bash 03_install_mysql_8x.sh \
  --pkg ./mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz \
  --port 3306 \
  --ip 10.186.59.11 \
  --server-id 5911
  
 sudo bash 03_install_mysql_8x.sh \
  --pkg ./mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz \
  --port 3306 \
  --ip 10.186.59.12 \
  --server-id 5912
  
 sudo bash 03_install_mysql_8x.sh \
  --pkg ./mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz \
  --port 3306 \
  --ip 10.186.59.14 \
  --server-id 5914
  
  cluster.rejoinInstance("10.186.59.11:4406") 
```

---

### 04\. `04_init_mysql_users.sh` — 数据库账户体系初始化

#### 功能说明

- 本机通过 Unix Socket 登录，全程在 **`SET SESSION sql_log_bin = 0;`** 下执行，不产生任何本地 GTID，保证建群时各节点 GTID 洁净。

- 默认仅初始化 `root@localhost` 与 `clusteruser`（自动授予 InnoDB Cluster / Clone / Router 所需全套权限），并支持幂等重复执行。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--root-dir <path>`|`/data/mysql`|MySQL 实例根目录|
|`--port <num>`|`3306`|MySQL 端口|
|`--mysql-bin <path>`|自动拼接|自定义 `mysql` 客户端路径|
|`--socket <path>`|自动拼接|自定义 `mysqld.sock` 路径|
|`--root-pwd <pwd>`|`Root@ChangeMe2026!`|`root@localhost` 密码|
|`--cluster-user <name>`|`clusteruser`|集群管理账号|
|`--cluster-host <host>`|`%`|集群管理账号允许来源网段|
|`--cluster-pwd <pwd>`|`Cluster@ChangeMe2026!`|集群管理账号密码|
|`--enable-bak <pwd>`|关闭|按需启用 `bak@localhost` 备份账号|
|`--enable-ops <pwd>`|关闭|按需启用 `ops_admin@%` 只读运维账号|
|`--enable-monitor <pwd>`|关闭|按需启用 `monitor@%` 监控账号|
|`--enable-dml <db:pwd>`|关闭|按需启用业务 DML 账号（格式：`库名:密码`）|

#### 使用示例

```Bash
# 在每台 MGR 节点分别执行一次
sudo bash 04_init_mysql_users.sh \
  --root-dir /data/mysql \
  --port 4406 \
  --root-pwd 'Root@Prod2026!' \
  --cluster-pwd 'Cluster@Prod2026!'
```

🌟

```Bash
sudo bash 04_init_mysql_users.sh \
  --root-dir /mysql \
  --mysql-bin /mysql/app/bin/mysql \
  --socket /mysql/data/3333/mysqld.sock \
  --port 3333 \
  --root-pwd 'Root@Prod2026!' \
  --cluster-pwd 'Cluster@Prod2026!'
```

---

### 05\. `05_install_mysql_shell.sh` — 单机安装 MySQL Shell 8\.0\+ / 8\.4\+

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--pkg <path>`|必填|MySQL Shell 安装包（`.deb` / `.rpm` / `.tar.gz` / `.tar.xz`）|
|`--install-dir <path>`|`/usr/local/mysql-shell`|压缩包解压路径（自动软链 `/usr/local/bin/mysqlsh`）|

#### 使用示例

```Bash
# Ubuntu / Debian
sudo bash 05_install_mysql_shell.sh --pkg /tmp/mysql-shell_8.4.10-1ubuntu24.04_amd64.deb

# RHEL / Rocky / AlmaLinux
sudo bash 05_install_mysql_shell.sh --pkg /tmp/mysql-shell-8.4.10-1.el9.x86_64.rpm
```

```Bash
# Ubuntu / Debian
sudo bash 05_install_mysql_shell.sh --pkg /tools/mysql-innodb-cluster-standalone/mysql-shell_8.4.10-1ubuntu24.04_amd64.deb

# RHEL / Rocky / AlmaLinux
sudo bash 05_install_mysql_shell.sh --pkg /tools/mysql-innodb-cluster-standalone/mysql-shell-8.4.10-1.el9.x86_64.rpm
```

```Bash
sudo bash 05_install_mysql_shell.sh --pkg ./mysql-shell-8.4.10-1.el8.x86_64.rpm
```

---

### 06\. `06_setup_innodb_cluster.sh` — 极简搭建 InnoDB Cluster \(MGR\)

#### 功能说明

按 MySQL 官方极简流程执行：`dba.checkInstanceConfiguration()` → `dba.configureInstance()` → `dba.createCluster('<集群名>')` → `cluster.addInstance(uri, {recoveryMethod})`；已入群节点自动跳过，支持幂等重跑。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--nodes <IP1,IP2,...>`|必填|MGR 节点 IP 列表（第 1 个为种子 Primary，推荐 3 或 5 个奇数节点）|
|`--port <num>`|`3306`|MySQL 业务端口|
|`--cluster-name <name>`|`prodCluster`|InnoDB Cluster 集群名|
|`--user <name>`|`clusteruser`|集群管理账号|
|`--password <pwd>`|必填|集群管理密码（通过环境变量安全传入，无需手动 URL 编码）|
|`--recovery <method>`|`clone`|新节点恢复方式：`clone`（推荐）/ `auto` / `incremental`|

#### 使用示例

```Bash
bash 06_setup_innodb_cluster.sh \
  --nodes "192.168.1.10,192.168.1.11,192.168.1.12" \
  --port 4406 \
  --cluster-name prodCluster \
  --user clusteruser \
  --password 'Cluster@Prod2026!'
```

> 密码要和04设置的一样
> 

```Bash
在任意一个MGR节点
bash 06_setup_innodb_cluster.sh \
  --nodes "10.186.59.11,10.186.59.12,10.186.59.14" \
  --port 4406 \
  --cluster-name prodCluster \
  --user clusteruser \
  --password 'Cluster@Prod2026!'
```

🌟

```Bash
在任意一个MGR节点
bash 06_setup_innodb_cluster.sh \
  --nodes "10.186.59.11,10.186.59.12,10.186.59.14" \
  --port 3333 \
  --cluster-name UATR6DBCluster \
  --user clusteruser \
  --password 'Cluster@Prod2026!'
```

---

### 07\. `07_install_mysql_router.sh` — 单机部署 MySQL Router（支持同机多实例）

#### 功能说明

- **按基础端口目录隔离**：默认在 `${ROUTER_DATA_ROOT}/${ROUTER_BASE_PORT}/` 下分别存放 `mysql-router-<版本号>` 与 `<实例名>`，同机管理多套 MGR 互不干扰。

- **自动防 HTTP 8443 端口冲突**：默认将 `--conf-set-option=http_server.port` 设为 `base-port + 2000`（如 `6446 -> 8446`，`6456 -> 8456`），彻底解决同机多实例争抢 8443 端口启动失败的问题。

- 默认以 `mysqlrouter:mysqlrouter` 运行，自动传递 `--report-host`，自动补齐父目录 `+x` 权限，并注册独立服务 `mysqlrouter_<实例名>.service`。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--pkg <path>`|必填|MySQL Router 二进制包（`.tar.xz` / `.tar.gz`）|
|`--target <IP:PORT>`|必填|目标 MGR 任意在线节点（如 `192.168.1.10:4406`）|
|`--user <name>`|`clusteruser`|集群管理用户名|
|`--password <pwd>`|必填|集群管理密码（通过 stdin 安全传入）|
|`--name <name>`|`myrouter01`|Router 实例名|
|`--base-port <num>`|`6446`|起始监听端口（自动派生 `+0 RW / +1 RO / +2 X-RW / +3 X-RO`）|
|`--http-port <num|AUTO>`|`AUTO`|HTTP REST 端口（`AUTO` 为 `base-port + 2000`）|
|`--data-root <path>`|`/data/mysql-router`|Router 根目录（实例位于 `<data-root>/<base-port>/<name>`）|
|`--base-dir <path>`|`<data-root>/<base-port>/mysql-router-<版本>`|自定义 Router 二进制目录|
|`--run-user / --run-group`|`mysqlrouter / mysqlrouter`|运行系统用户与组|
|`--bind-address <ip>`|`0.0.0.0`|监听地址|
|`--account-host <pattern>`|`%`|Router 内部账号来源网段|
|`--report-host <ip|host>`|自动探测本机 IP|向集群注册的本机地址|

#### 使用示例

```Bash
# 实例 1：端口隔离在 /data/mysql-router/6446/（HTTP 自动 8446）
sudo bash 07_install_mysql_router.sh \
  --pkg /tmp/mysql-router-8.4.10-linux-glibc2.28-x86_64.tar.xz \
  --target 192.168.1.10:4406 \
  --user clusteruser \
  --password 'Cluster@Prod2026!' \
  --name myrouter01 \
  --base-port 6446 \
  --report-host 192.168.1.15

# 同机实例 2：端口隔离在 /data/mysql-router/6456/（HTTP 自动 8456，与实例 1 零冲突）
sudo bash 07_install_mysql_router.sh \
  --pkg /tmp/mysql-router-8.4.10-linux-glibc2.28-x86_64.tar.xz \
  --target 192.168.1.20:3306 \
  --user clusteruser \
  --password 'Cluster2@Prod2026!' \
  --name myrouter02 \
  --base-port 6456 \
  --report-host 192.168.1.15
```

```Bash
在router节点 ，如 10.186.59.15:Router01

sudo bash 07_install_mysql_router.sh \
  --pkg /data/software/mysql-innodb-cluster-standalone/mysql-router-8.4.10-linux-glibc2.28-x86_64.tar.xz \
  --target 10.186.59.11:4406 \
  --user clusteruser \
  --password 'Cluster@Prod2026!' \
  --name myrouter01 \
  --base-port 6446 \
  --report-host 10.186.59.15
```

🌟

```Bash
在router节点 ，如 10.186.59.15:Router01 
  --report-host  为本机IP
  --target 10.186.59.12:3306 任意一个MGR节点

sudo bash 07_install_mysql_router.sh \
  --pkg ./mysql-router-8.4.10-linux-glibc2.28-x86_64.tar.xz \
  --target 10.186.59.12:3333 \
  --user clusteruser \
  --password 'Cluster@Prod2026!' \
  --name UATR6DBRouter002 \
  --base-port 7446 \
  --data-root /mysql/data \
  --base-dir /mysql/app \
  --report-host 10.186.59.15
```

---

### 08\. `08_cleanup_mysql_env.sh` — 单机安全回滚与清理

#### 功能说明

按范围（`mgr` / `router` / `all`）停止并移除对应 systemd 服务、清理残留进程并删除指定端口/实例目录；支持 `--router-port` 清理按端口隔离的 Router 实例目录（该端口下无其他实例时自动连带清理对应二进制目录与空端口目录）。默认要求输入 `YES` 确认。

**按端口号自动反推全部真实路径**：

- **MySQL \(****`--port <端口>`****\)**：自动按顺序检查 `/etc/systemd/system/mysqld_<端口>.service` → 运行中的 `mysqld` 进程 → 匹配端口的 `my.cnf`（含 `/etc/my.cnf`），自动解析出真实的 `basedir`、`datadir`、`tmpdir`、`log_bin`、`innodb_log_group_home_dir`、`relay_log`、`log_error`、`slow_query_log_file`，无需手敲一堆路径也能彻底清理自定义安装环境。

- **Router \(****`--router-port <端口>`****\)**：自动扫描 `/etc/systemd/system/mysqlrouter_*.service` 并核对 `mysqlrouter.conf` 监听端口，反推出真实实例名、实例目录与二进制目录。

**三级优先级与自定义扩展**：路径优先级为 **`命令行显式传参`**** \> ****`按端口自动探测`**** \> ****`默认拼接路径`**；支持 `--my-cnf`、`--base-dir`、`--data-dir`、`--etc-dir`、`--binlog-dir`、`--redolog-dir`、`--relaylog-dir`、`--tmp-dir` 以及逗号分隔的 `--extra-paths` 追加清理任意额外目录。

**安全防误删与透明预演**：内置受保护系统目录白名单（绝不整目录删除 `/`、`/etc`、`/var/log`、`/tmp`、`/mysql`、`/data` 等；`/etc/my.cnf` 仅删单文件）；新增 `--dry-run` 预演模式，删除前打印带来源标注（`[命令行指定]` / `[端口自动探测]` / `[默认拼接]`）的完整清单，清理完成后自动输出可直接复制的残留复核命令。

#### 关键参数

|参数|默认值|说明|
|---|---|---|
|`--scope <mgr|router|all>`|`all`|清理范围|
|`--root-dir <path>`|`/data/mysql`|MySQL 实例根目录|
|`--port <num>`|`3306`|待清理的 MySQL 端口|
|`--router-root <path>`|`/data/mysql-router`|Router 根目录|
|`--router-port <num>`|`6446`|待清理的 Router 基础监听端口|
|`--router-name <name>`|`myrouter01`|待清理的 Router 实例名|
|`--router-base-dir <path>`|空|可选：显式指定需连带清理的 Router 二进制目录|
|`--force`|关闭|跳过 `YES` 二次确认（生产慎用）|

#### 使用示例

```Bash
# 1. 仅传端口号，先预演查看自动反推出来的全部真实路径（推荐）
sudo bash 08_cleanup_mysql_env.sh --by-script 03 --port 3306 --dry-run

# 2. 正式清理 3306 实例（自动识别 /mysql/app、/mysql/data/3306、/etc/my.cnf 等自定义目录）
sudo bash 08_cleanup_mysql_env.sh --by-script 03 --port 3306

# 3. 命令行覆盖指定路径并附加额外清理目录
sudo bash 08_cleanup_mysql_env.sh --scope mgr --port 4406 --data-dir /mnt/data4406 --extra-paths "/backup/4406,/mnt/tmp4406"

# 4. 仅传 Router 端口自动探测并清理对应 Router 实例
sudo bash 08_cleanup_mysql_env.sh --by-script 07 --router-port 6446
```

### 09\_deploy\_dr\_adminapi\.sh  DR节点部署

- 用户先手动完成 `03_install_mysql_8x.sh --dr yes`、`04_init_mysql_users.sh`、`05_install_mysql_shell.sh` 

**Step 1** 通过 MySQL Shell AdminAPI（`mysqlsh --no-defaults` \+ `cluster.addReplicaInstance()`）挂载 DR 为 Cluster Read Replica；

**Step 2** 自动调用同目录 `10_verify_dr_adminapi.sh` 完成 5 项生产级验收（加 `--skip-verify` 可跳过

- 10\_verify\_dr\_adminapi\.sh为检查脚本

```Bash
# 1. 手动完成 03 (--dr yes) / 04 / 05 后，预演检查参数
bash 09_deploy_dr_adminapi.sh --cluster-ip 10.186.65.29 --cluster-pwd 'Cluster@Prod2026!' --dr-ip 10.186.65.50 --dr-label dr01 --dry-run

# 2. 正式挂载 DR 并自动调用 10 脚本完成 5 项验收（或直接修改脚本顶部默认值后无参执行）
bash 09_deploy_dr_adminapi.sh --cluster-ip 10.186.65.29 --cluster-pwd 'Cluster@Prod2026!' --dr-ip 10.186.65.50 --dr-label dr01

# 3. 后续随时独立复验 DR 状态
bash 10_verify_dr_adminapi.sh --cluster-ip 10.186.65.29 --cluster-pwd 'Cluster@Prod2026!' --dr-ip 10.186.65.50 --dr-label dr01
```

🌟

```Bash
# 1. 使用 03 脚本独立安装 DR 节点 MySQL（--dr yes + 自定义 server-id）
sudo bash 03_install_mysql_8x.sh \
  --pkg ./mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz \
  --port 3333 --ip 10.186.59.15 --server-id 5915 --dr yes
  
【DR 节点 执行04】
sudo bash 04_init_mysql_users.sh \
  --root-dir /mysql \
  --mysql-bin /mysql/app/bin/mysql \
  --socket /mysql/data/3333/mysqld.sock \
  --port 3333 \
  --root-pwd 'Root@Prod2026!' \
  --cluster-pwd 'Cluster@Prod2026!'

# 1. 手动完成 03 (--dr yes) install mysql / **04 [初始化用户]**/ 05 install mysqlsh 后，预演检查参数
bash 09_deploy_dr_adminapi.sh --cluster-ip 10.186.59.11 --cluster-port 3333 --cluster-pwd 'Cluster@Prod2026!' --dr-ip 10.186.59.15 --dr-port 3333  --dr-label dr01 --dry-run
# 1. 挂载 DR 并自动调用 10 验收（端口 3307）
bash 09_deploy_dr_adminapi.sh \
  --cluster-ip 10.186.59.11 --cluster-port 3333 \
  --cluster-pwd 'Cluster@Prod2026!' \
  --dr-ip 10.186.59.15 --dr-port 3333 --dr-label dr01

# 2. 单独执行 10 验收（端口 3307）
bash 10_verify_dr_adminapi.sh \
  --cluster-ip 10.186.59.11 --cluster-port 3333 \
  --cluster-pwd 'Cluster@Prod2026!' \
  --dr-ip 10.186.59.15 --dr-port 3333 --dr-label dr01

# 4. 使用 08 脚本按部署脚本名精准清理，并按末尾提示命令复核无残留
sudo bash 08_cleanup_mysql_env.sh --by-script 03_install_mysql_8x.sh --port 3306
sudo bash 08_cleanup_mysql_env.sh --by-script 09_deploy_dr_adminapi.sh --config ./dr_replica.conf
sudo bash 08_cleanup_mysql_env.sh --by-script 07_install_mysql_router.sh --router-port 6446 --router-name myrouter01
```

---

## 三、部署后快速验收命令

```Bash
# 1. 检查 MySQL 服务状态与错误日志
systemctl status mysqld_4406.service --no-pager
tail -n 30 /data/mysql/4406/data/mysql-error.log

# 2. 查看 InnoDB Cluster 集群状态与已注册 Router（若密码含 @ 等特殊字符，URI 中请用 %40）
LC_ALL=C.UTF-8 mysqlsh clusteruser@192.168.1.10:4406 --js -e "var c=dba.getCluster(); print(JSON.stringify(c.status({extended:1}), null, 2)); print(JSON.stringify(c.listRouters(), null, 2));"

# 3. 验证 Router RW (主库 read_only=0) 与 RO (从库轮询 read_only=1)
mysql -h192.168.1.15 -P6446 -uclusteruser -p -e "SELECT @@hostname, @@port, @@read_only, @@super_read_only;"
for i in 1 2 3; do mysql -h192.168.1.15 -P6447 -uclusteruser -p -Nse "SELECT 'RO#'$i, @@hostname, @@read_only;"; done
```

```Bash
LC_ALL=C.UTF-8 mysqlsh clusteruser@10.186.59.12:4406 --js -e "var c=dba.getCluster(); print(JSON.stringify(c.status({extended:1}), null, 2)); print(JSON.stringify(c.listRouters(), null, 2));"

LC_ALL=C.UTF-8 mysqlsh clusteruser@10.186.59.15:6446 --js -e "var c=dba.getCluster(); print(JSON.stringify(c.status({extended:1}), null, 2)); print(JSON.stringify(c.listRouters(), null, 2));"

输入密码 Cluster@Prod2026!

或是

LC_ALL=C.UTF-8 mysqlsh 'clusteruser:Cluster%40Prod2026!@10.186.59.15:6446' --js -e "var c=dba.getCluster(); print(JSON.stringify(c.status({extended:1}), null, 2)); print(JSON.stringify(c.listRouters(), null, 2));"

/data/mysql/4406/base/bin/mysql -h10.186.59.15 -P6446 -uclusteruser -pCluster@Prod2026! -e "SELECT @@hostname, @@port, @@read_only, @@super_read_only;"


for i in 1 2 3; do
  /data/mysql/4406/base/bin/mysql -h10.186.59.15 -P6447 -uclusteruser -p'Cluster@Prod2026!' \
    -Nse "SELECT CONCAT('RO#',$i), @@hostname, @@read_only;"
done


cluster.setPrimaryInstance("10.186.59.12:3307")
```
