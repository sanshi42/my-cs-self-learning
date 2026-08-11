# 本机 SSD MinIO 替代 K8s MinIO：逐命令实践指南

> 适用环境：`private-huanglei` namespace，本机 IP `192.168.100.18`。
> 事实最后核对时间：2026-08-09。
>
> 一次只输入一个 `bash` 代码块。看懂结果，满足“继续”条件后再输入下一条。
> 不要整章复制到终端。

**网络安全边界：本方案只用于可信、隔离的开发 LAN，不适用于生产。** MinIO 与
Harbor 使用 HTTP，没有 TLS；本机 9000/9001 和节点 NodePort 也会暴露服务。维护
者必须用主机防火墙或网络 ACL 只允许 Kubernetes 节点和可信管理机访问。无法限制
来源时停止，不要部署。

生产环境至少需要 TLS、最小权限 service account、Kubernetes Secret、网络策略和
高可用设计，不能复用本文的 root 单节点方案。

## 开始前

### 目标

业务继续使用 `minio-svc:9000`，只把 Service 后面的 MinIO 从 K8s Pod 换成本机
NVMe SSD：

~~~mermaid
flowchart LR
    A["业务 Pod"] --> B["minio-svc:9000"]
    B --> C["迁移前：minio-sts-0"]
    B --> D["迁移后：192.168.100.18:9000"]
    C --> E["旧 PVC，始终保留"]
    D --> F["/home/huanglei/minio-data"]
~~~

MinIO 可以先这样理解：

- bucket：装文件的大箱子。
- object：箱子中的文件。
- object key：文件名，例如 `task/123/result.json`。
- `mc`：MinIO 命令行客户端。
- Service：业务使用的固定地址。
- Endpoints、EndpointSlice：Service 后面的真实地址。
- PVC：旧 MinIO 的磁盘；StatefulSet 缩容到 `0` 时仍保留。

### 最重要的顺序

~~~text
停写 -> 同步 -> 比较 -> 改路由 -> 验证 -> 恢复业务
~~~

正向方向固定为 `old -> local`。恢复方向固定为 `local -> old`。

`mc mirror --remove` 会删除目标端独有对象。无法证明哪边是唯一真相源时，禁止
使用它。

### 本文只支持这个简单场景

- 单 Pod、单副本 MinIO。
- bucket 未启用 versioning、Object Lock、lifecycle、replication。
- 没有自定义 user、group、service account、IAM policy 或 site replication。
- 所有 writer 都能在维护窗口停止。

任一条件不成立就停止。复杂 MinIO 不能照本文直接迁移。

永远不要删除：

- `minio-data-pvc-minio-sts-0`
- `minio-svc-headless`
- `/home/huanglei/minio-data`
- 旧 StatefulSet、Service 或 PVC

### 当前环境

| 项目 | 值 |
|---|---|
| namespace | `private-huanglei` |
| 本机固定 IP | `192.168.100.18` |
| Kubernetes 节点 IP | `192.168.100.51` |
| 本机容器 | `minio-private-huanglei` |
| 本机数据目录 | `/home/huanglei/minio-data` |
| 旧 MinIO | `statefulset/minio-sts`、`pod/minio-sts-0` |
| 旧 PVC | `minio-data-pvc-minio-sts-0` |
| API / Console | `9000` / `9001` |
| NodePort | `26649` / `9836` |
| Harbor 镜像 digest | `sha256:93ad28652660ea8739f3d85b9393692e9ce59fdd2d4549b4cfa7d8f1d194dd0b` |
| Docker 本地镜像 | `infra-minio-private-huanglei:2022.4.9.1-x86` |
| 镜像配置 ID | `sha256:2ac5e3dfdcbaa0ea09ba9a438214234a15bbbd5a1a04c8b679046b42ac214a40` |

9 个 bucket：

~~~text
ex-data-annotation
ex-deepidp-dps
ex-dohb-df
ex-dohb-dp
ex-dohb-fs
ex-dohb-ikb
ex-dohb-infra
inference-model
ocr
~~~

`ex-data-annotation`、`inference-model`、`ocr` 为 `public`，其余为 `private`。

9 个业务 Deployment：

~~~text
dp-be-deploy
dp-fe-deploy
dps-core-deploy
fs-be-deploy
fs-core-deploy
fs-fe-deploy
infra-be-deploy
infra-fe-deploy
infra-gateway-deploy
~~~

历史迁移结果为 `14,521` objects、`5,056,537,238` bytes。它只能帮助判断数量级，
不能作为下一次验收值。每次都要读取当时的真实数字。

下面每张操作卡只写两类说明：

- **作用**：命令做什么。
- **判断**：看哪个输出；什么结果继续，什么结果停止。

常见命令词先记住：

- `kubectl -n private-huanglei`：只操作这个 namespace。
- `get`：读取，不修改。
- `-o wide`：多显示 IP、节点等字段。
- `exec minio-sts-0 --`：进入旧 MinIO Pod 执行后面的命令。
- `| tee 文件`：屏幕显示结果，同时保存一份。
- `jsonpath`：只取资源中的某个字段。
- `scale --replicas=N`：把期望 Pod 数量改成 N。
- `patch`：只修改资源中的指定字段，不重建整个资源。

---

# 第一部分：检查与快照

## 1. 只读检查

### 1.1 确认集群

~~~bash
kubectl config current-context
~~~

**作用**：显示 `kubectl` 当前连接的集群。<br>
**判断**：确认它是包含 `private-huanglei` 的 `192.168.100.51` 集群；不能确认就停止。

### 1.2 确认数据目录落在 `/home`

~~~bash
findmnt -T /home/huanglei -o TARGET,SOURCE,FSTYPE,OPTIONS
~~~

**作用**：从路径反查真实磁盘分区。<br>
**判断**：应看到 `/home` 来自 `/dev/nvme0n1p3`；其他设备停止。

### 1.3 确认是 SSD

~~~bash
lsblk -d -o NAME,ROTA,SIZE,MODEL /dev/nvme0n1
~~~

**作用**：查看磁盘类型；`ROTA` 表示是否为旋转机械盘。<br>
**判断**：`ROTA=0` 且型号包含 `SSD` 才继续；`ROTA=1` 停止。

### 1.4 确认剩余空间

~~~bash
df -h /home/huanglei
~~~

**作用**：查看 `/home` 的可用空间。<br>
**判断**：2026-08-09 约有 `414G` 可用；空间小于源数据两倍或接近满盘时停止。

### 1.5 确认本机 IP

~~~bash
ip -br -4 address show
~~~

**作用**：显示本机 IPv4 地址。<br>
**判断**：联网网卡必须有 `192.168.100.18/24`，且路由器已做 DHCP 保留。

### 1.6 确认 Docker

~~~bash
docker version
~~~

**作用**：检查 Docker 客户端和后台服务。<br>
**判断**：同时看到 `Client`、`Server` 才继续；权限错误或无法连接就停止。

### 1.7 查看 MinIO 端口

~~~bash
ss -ltnp '( sport = :9000 or sport = :9001 )'
~~~

**作用**：查看 9000、9001 的监听者。<br>
**判断**：空输出表示空闲；已有监听必须确认来自 `minio-private-huanglei`，否则停止。

### 1.8 确认旧 MinIO 和 PVC

~~~bash
kubectl -n private-huanglei get statefulset/minio-sts pod/minio-sts-0 pvc/minio-data-pvc-minio-sts-0 -o wide
~~~

**作用**：查看旧控制器、Pod 和数据盘。<br>
**判断**：StatefulSet、Pod 均为 `1/1`，Pod 为 `Running`，PVC 为 `Bound` 才继续。

### 1.9 确认当前 Endpoints

~~~bash
kubectl -n private-huanglei get service/minio-svc endpoints/minio-svc -o wide
~~~

**作用**：查看业务 Service 和后端地址。<br>
**判断**：迁移前只能有一个旧 Pod IP；出现本机 IP 或两个 IP 时先查清真相源。

### 1.10 确认当前 EndpointSlice

~~~bash
kubectl -n private-huanglei get endpointslice -l kubernetes.io/service-name=minio-svc -o wide
~~~

**作用**：查看另一份 Service 路由记录。<br>
**判断**：它必须与 Endpoints 一致；同时出现新旧 IP 时停止。

### 1.11 找出所有可能的 writer

~~~bash
kubectl -n private-huanglei get deployment,statefulset,job,cronjob
~~~

**作用**：查看 namespace 内可能写 MinIO 的工作负载。<br>
**判断**：必须能解释所有资源；存在 writer Job 或 CronJob 时先停止或 suspend，不能继续。

这条命令看不到集群外程序。还要人工确认没有脚本、浏览器用户或其他服务通过
NodePort 或本机 9000 直接写数据。

## 2. 保存回滚快照

### 2.1 让 pipeline 任何一段失败都算失败

~~~bash
set -o pipefail
~~~

**作用**：后面的 `kubectl | tee` 若 `kubectl` 失败，整条命令也会失败。<br>
**判断**：成功时无输出；终端重开后必须重新输入。

### 2.2 选择本次目录

~~~bash
export RUN_DIR=/home/huanglei/minio-migration/attempt-01
~~~

**作用**：给本次快照目录起短名字。<br>
**判断**：第二次练习改为 `attempt-02`；终端重开后仍要恢复原编号。

### 2.3 创建全新目录

先创建公共父目录：

~~~bash
mkdir -p /home/huanglei/minio-migration
~~~

**作用**：只准备存放每次快照的公共目录。<br>
**判断**：成功时无输出；权限错误或只读文件系统就停止。

再创建本次专用目录：

~~~bash
mkdir "$RUN_DIR"
~~~

**作用**：创建目录；这里故意不使用 `-p`。<br>
**判断**：无输出才继续；`File exists` 表示编号已用，换新编号，不能覆盖旧快照。

### 2.4 保存 Deployment 和 StatefulSet 副本数

~~~bash
kubectl -n private-huanglei get deployment,statefulset -o custom-columns=KIND:.kind,NAME:.metadata.name,REPLICAS:.spec.replicas | tee "$RUN_DIR/workloads-before.txt"
~~~

**作用**：显示并保存原副本数。<br>
**判断**：9 个业务 Deployment 和 `minio-sts` 都必须存在且有数字。

### 2.5 保存 Service selector

~~~bash
kubectl -n private-huanglei get service minio-svc -o jsonpath='{.spec.selector}{"\n"}' | tee "$RUN_DIR/selector-before.txt"
~~~

**作用**：保存 Service 原来的 Pod 选择条件。<br>
**判断**：当前应为 `{"app":"minio"}`；不同就停止，回滚不能硬编码。

### 2.6 保存 Endpoints

~~~bash
kubectl -n private-huanglei get endpoints minio-svc -o yaml | tee "$RUN_DIR/endpoints-before.yaml"
~~~

**作用**：保存切换前旧 Pod IP 和端口。<br>
**判断**：只能有一个旧 IP，端口名必须为 `minio-http`、`console-port`。

### 2.7 保存 EndpointSlice

~~~bash
kubectl -n private-huanglei get endpointslice -l kubernetes.io/service-name=minio-svc -o yaml | tee "$RUN_DIR/slices-before.yaml"
~~~

**作用**：保存旧 slice 的名称、manager 和 IP，切换时用来精确识别残留。<br>
**判断**：文件中只有旧 Pod IP；出现本机 IP 时停止。

### 2.8 确认四份快照都非空

~~~bash
wc -c "$RUN_DIR/workloads-before.txt" "$RUN_DIR/selector-before.txt" "$RUN_DIR/endpoints-before.yaml" "$RUN_DIR/slices-before.yaml"
~~~

**作用**：显示每个文件的字节数。<br>
**判断**：四个数字都大于 `0` 才继续；任一为 `0` 立即停止。

---

# 第二部分：准备本机 MinIO

当前本机容器已经存在。首次从 Harbor 导入镜像、创建容器请先完成附录 A。

## 3. 复用现有容器

### 3.1 查看容器

~~~bash
docker ps -a --filter name=^/minio-private-huanglei$
~~~

**作用**：精确查找目标容器，包括已停止状态。<br>
**判断**：`Up` 继续；`Exited` 执行下一条启动命令；没有容器行则做附录 A。

仅在状态为 `Exited` 时输入：

~~~bash
docker start minio-private-huanglei
~~~

**作用**：启动已存在的容器，不创建新容器、不删除数据。<br>
**判断**：必须输出 `minio-private-huanglei`，然后继续 3.2。

### 3.2 验证容器配置

~~~bash
docker inspect minio-private-huanglei --format 'status={{.State.Status}} configured_image={{.Config.Image}} image_id={{.Image}} restart={{.HostConfig.RestartPolicy.Name}} memory={{.HostConfig.Memory}} cpus={{.HostConfig.NanoCpus}} mounts={{range .Mounts}}{{.Source}}:{{.Destination}} {{end}} ports={{json .HostConfig.PortBindings}}'
~~~

**作用**：显示关键配置，不显示凭据。<br>
**判断**：必须是本地镜像名、配置 ID `sha256:2ac5...a40`、`unless-stopped`、
2 CPU、1000m 内存、正确挂载和本机两个端口；任一不符就停止。

### 3.3 检查本机健康

~~~bash
curl -sS -o /dev/null -w '%{http_code}\n' http://192.168.100.18:9000/minio/health/live
~~~

**作用**：请求 MinIO 存活接口，只打印 HTTP 状态码。<br>
**判断**：必须为 `200`。

## 4. 配置 mc alias

### 4.1 配置 old

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- sh -c 'mc alias set old http://127.0.0.1:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

**作用**：在旧 Pod 内把旧 MinIO 命名为 `old`。<br>
**判断**：出现 `Added 'old' successfully` 才继续；值在 Pod 内展开，不会打印凭据。

### 4.2 配置 local

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- sh -c 'mc alias set local http://192.168.100.18:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

**作用**：从旧 Pod 访问本机 MinIO。<br>
**判断**：出现 `Added 'local' successfully` 才继续；超时或认证失败就停止。

### 4.3 保存停写前 bucket 清单

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ls old | tee "$RUN_DIR/buckets-before-stop.txt"
~~~

**作用**：显示并保存源 bucket。<br>
**判断**：必须正好是开头列出的 9 个 bucket。

### 4.4 查看本机 bucket

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ls local
~~~

**作用**：判断本机是否为空或保留上次练习数据。<br>
**判断**：有陌生 bucket，或本机可能有独有业务数据时停止，禁止使用 `--remove`。

---

# 第三部分：可重复使用的操作卡

先读懂这些卡。正向迁移和回滚都引用它们，不再复制同一套命令。

**尖括号规则：命令中仍有 `<` 或 `>` 时，禁止输入终端。** Shell 可能把它当成
文件重定向，而不是普通文字。必须先替换所有占位符。

例如，C1 的第一次完整命令是：

~~~bash
kubectl -n private-huanglei scale deployment/dp-be-deploy --replicas=0
~~~

操作卡 A 第一次使用 `old/ex-data-annotation`。操作卡 D 正向迁移这个 bucket
时，D2 的完整命令是：

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc mirror --overwrite --remove old/ex-data-annotation local/ex-data-annotation
~~~

## 操作卡 A：审计一个 bucket

把 `<SIDE>` 换成 `old` 或 `local`，把 `<BUCKET>` 换成一个真实名称。一次只检查
一个 bucket。

### A1. versioning

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc version info <SIDE>/<BUCKET>
~~~

**作用**：检查是否保存多个对象版本。<br>
**判断**：只有 `is un-versioned` 可继续；enabled 或 suspended 都停止。

### A2. Object Lock

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc retention info --default <SIDE>/<BUCKET>
~~~

**作用**：检查默认保留锁。<br>
**判断**：当前应显示 `does not support locking`；出现 retention 模式或期限就停止。

### A3. lifecycle

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ilm rule ls <SIDE>/<BUCKET>
~~~

**作用**：检查自动过期、转存或删除规则。<br>
**判断**：当前应显示 `lifecycle configuration does not exist`；有任何规则就停止。

### A4. bucket replication

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc replicate ls <SIDE>/<BUCKET>
~~~

**作用**：检查 bucket 复制规则。<br>
**判断**：当前应显示 `replication configuration not set`；有规则就停止。

### A5. 匿名策略

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc anonymous get <SIDE>/<BUCKET>
~~~

**作用**：读取未登录用户权限。<br>
**判断**：只能是记录中的 `public` 或 `private`；`download`、`upload`、自定义策略停止。

### A6. 对象数和 bytes

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc du --json <SIDE>/<BUCKET>
~~~

**作用**：统计对象数和总大小。<br>
**判断**：记录 JSON 中 `objects`、`size`；`status` 不是 `success` 就停止。

## 操作卡 B：审计 MinIO 服务级配置

把 `<SIDE>` 换成 `old` 或 `local`。这张卡每个 MinIO 只执行一次。

### B1. user

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc admin user list <SIDE>
~~~

**作用**：列出 root 之外的用户。<br>
**判断**：当前应无输出；出现任何用户就停止。

### B2. group

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc admin group list <SIDE>
~~~

**作用**：列出 IAM group。<br>
**判断**：当前应无输出；出现任何 group 就停止。

### B3. root service account

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- sh -c 'mc admin user svcacct ls <SIDE> "$MINIO_ROOT_USER"'
~~~

**作用**：检查 root 名下的 service account。<br>
**判断**：必须显示 `No service accounts found`；存在任一账号就停止。

### B4. IAM policy

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc admin policy list <SIDE>
~~~

**作用**：列出 IAM policy。<br>
**判断**：只能有 `consoleAdmin`、`diagnostics`、`readonly`、`readwrite`、`writeonly`。

### B5. site replication

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc admin replicate info <SIDE>
~~~

**作用**：检查整站复制。<br>
**判断**：当前旧版本会显示 API 在 `mode-server-fs` 不受支持，代表没有这项配置；
若显示已配置 site replication 就停止。

## 操作卡 C：停止所有 writer

### C1. 逐个缩容 9 个 Deployment

~~~bash
kubectl -n private-huanglei scale deployment/<DEPLOYMENT> --replicas=0
~~~

**作用**：停止一个业务 Deployment。<br>
**判断**：每个名称都显示 `scaled`；不要缩容 MySQL、Redis 或 `minio-sts`。

### C2. 看实际 Pod

~~~bash
kubectl -n private-huanglei get pods
~~~

**作用**：确认 Pod 真正消失，不只看 Deployment 数字。<br>
**判断**：9 个业务 Pod 全部消失才继续；`Terminating` 也算未完成。

### C3. 再查 Job、CronJob

~~~bash
kubectl -n private-huanglei get job,cronjob
~~~

**作用**：防止定时任务在维护窗口启动。<br>
**判断**：必须证明没有 writer Job/CronJob；若存在，先 suspend 或停止，不得继续。

### C4. 停写后重列 bucket

C4、C5 只用于正向迁移。回滚时旧 Pod 尚未启动，只执行 C1-C3。

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ls old | tee "$RUN_DIR/buckets-after-stop.txt"
~~~

**作用**：获取停写后的权威 bucket 清单。<br>
**判断**：仍应正好是 9 个。

### C5. 比较两次清单

~~~bash
diff -u "$RUN_DIR/buckets-before-stop.txt" "$RUN_DIR/buckets-after-stop.txt"
~~~

**作用**：比较停写前后 bucket 名称。<br>
**判断**：无输出才继续；出现 `+`、`-` 行就重新审计。

## 操作卡 D：同步一个 bucket

先明确 `<SOURCE>` 和 `<TARGET>`，再输入命令。

### D1. 创建目标 bucket

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc mb --ignore-existing <TARGET>/<BUCKET>
~~~

**作用**：创建目标 bucket，已存在时跳过。<br>
**判断**：目标存在才继续。

### D2. 精确同步

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc mirror --overwrite --remove <SOURCE>/<BUCKET> <TARGET>/<BUCKET>
~~~

**作用**：以源覆盖目标，并删除目标独有对象。最后两个参数严格是“源、目标”。<br>
**判断**：只有源是唯一真相源时才能输入；方向不确定、网络报错或存在数据分叉就停止。

### D3. 恢复 public 策略

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc anonymous set public <TARGET>/<BUCKET>
~~~

**作用**：把公开 bucket 设为 `public`。<br>
**判断**：只用于 `ex-data-annotation`、`inference-model`、`ocr`。

### D4. 恢复 private 策略

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc anonymous set private <TARGET>/<BUCKET>
~~~

**作用**：把其他 6 个 bucket 设为 `private`。<br>
**判断**：D3、D4 二选一，不是都执行。

## 操作卡 E：比较一个 bucket

### E1. 源统计

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc du --json <SOURCE>/<BUCKET>
~~~

### E2. 目标统计

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc du --json <TARGET>/<BUCKET>
~~~

**作用**：E1、E2 分别读取源和目标的 `objects`、`size`。<br>
**判断**：两个数字必须分别相等；任一不同就停止。

### E3. 名称、大小、时间比较

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc diff <SOURCE>/<BUCKET> <TARGET>/<BUCKET>
~~~

**作用**：比较对象名、大小和时间。<br>
**判断**：必须无输出；`<`、`>`、`!` 都代表差异。

`mc diff` 不比较对象实际内容、全部 metadata 或 checksum。法规级迁移需要另做
逐对象 checksum，不得把本卡当成逐字节证明。

### E4. 策略比较

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc anonymous get <TARGET>/<BUCKET>
~~~

**作用**：读取目标策略。<br>
**判断**：必须等于源端记录。

## 操作卡 F：检查 Service 路由

### F1. selector

~~~bash
kubectl -n private-huanglei get service minio-svc -o jsonpath='{.spec.selector}{"\n"}'
~~~

**作用**：判断 Service 是自动选 Pod，还是使用手工 Endpoints。<br>
**判断**：切本机后应为空；恢复旧 MinIO 后应与快照一致。

### F2. Endpoints

~~~bash
kubectl -n private-huanglei get endpoints minio-svc -o wide
~~~

**作用**：查看 Service 真实地址。<br>
**判断**：只能出现当前目标的一套 IP，不能同时出现新旧 IP。

### F3. EndpointSlice 精简视图

~~~bash
kubectl -n private-huanglei get endpointslice -l kubernetes.io/service-name=minio-svc -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels.endpointslice\.kubernetes\.io/managed-by}{"\t"}{.endpoints[*].addresses[*]}{"\n"}{end}'
~~~

**作用**：每行显示 slice 名称、manager 和地址。<br>
**判断**：全部行只能包含当前目标 IP；新旧 IP 共存时绝不能恢复业务。

### F4. 从 Pod 连接 Service

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- sh -c 'mc alias set via-service http://minio-svc:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

**作用**：按业务相同地址连接 MinIO。<br>
**判断**：必须显示 alias 添加成功。

### F5. 通过 Service 列 bucket

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ls via-service
~~~

**作用**：确认 Service 后面能看到数据。<br>
**判断**：必须正好是 9 个 bucket。

## 操作卡 G：写、读、删和 NodePort 验收

### G1. 写

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc cp /etc/hostname via-service/ex-deepidp-dps/__minio_migration_check__/attempt-01-hostname.txt
~~~

**作用**：通过 Service 上传一个临时对象。<br>
**判断**：必须显示上传成功。

### G2. 读

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc cat via-service/ex-deepidp-dps/__minio_migration_check__/attempt-01-hostname.txt
~~~

**作用**：读回临时对象。<br>
**判断**：应看到类似 `minio-sts-0` 的 hostname。

### G3. 删

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc rm via-service/ex-deepidp-dps/__minio_migration_check__/attempt-01-hostname.txt
~~~

**作用**：删除临时对象。<br>
**判断**：必须显示 `Removed`。

### G4. 确认不存在

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc stat via-service/ex-deepidp-dps/__minio_migration_check__/attempt-01-hostname.txt
~~~

**作用**：确认临时对象已删除。<br>
**判断**：这里出现 `Unable to stat` 或 `not exist` 是通过；仍有对象详情就停止。

### G5. API NodePort

~~~bash
curl -sS -o /dev/null -w '%{http_code}\n' http://192.168.100.51:26649/minio/health/live
~~~

**作用**：确认 API NodePort 仍可用。<br>
**判断**：必须为 `200`。

### G6. Console NodePort

~~~bash
curl -sS -o /dev/null -w '%{http_code}\n' http://192.168.100.51:9836/
~~~

**作用**：确认 Console NodePort 可达。<br>
**判断**：`200`、`302`、`303`、`307` 可继续；连接失败或 `5xx` 停止。

## 操作卡 H：按快照恢复业务

### H1. 打开副本快照

~~~bash
less "$RUN_DIR/workloads-before.txt"
~~~

**作用**：查看每个 Deployment 原副本数；按 `q` 退出。<br>
**判断**：快照缺失或名称不完整时停止。

### H2. 逐个恢复

~~~bash
kubectl -n private-huanglei scale deployment/<DEPLOYMENT> --replicas=<原副本数>
~~~

**作用**：按快照恢复一个 Deployment。<br>
**判断**：不得凭记忆统一写成 `1`；每个都必须显示 `scaled`。

### H3. 每个都等到 Ready

~~~bash
kubectl -n private-huanglei rollout status deployment/<DEPLOYMENT> --timeout=5m
~~~

**作用**：等待当前 Deployment 真正就绪。<br>
**判断**：显示 `successfully rolled out` 后再处理下一个；超时就停止。

---

# 第四部分：正向迁移 old -> local

## 5. old-only 门禁与停机前审计

不能只因为当前 Service 指向 old，就断言 old 一直是唯一真相源。停写前先完成：

1. 执行 F1；selector 必须与快照相同。
2. 执行 F2、F3；Endpoints 和全部 slice 只能指向旧 Pod 当前 IP。
3. 输入下面命令；旧 StatefulSet 必须为 `1`。

~~~bash
kubectl -n private-huanglei get statefulset minio-sts -o jsonpath='{.spec.replicas}{"\n"}'
~~~

**作用**：确认旧 MinIO 是当前运行中的服务端。<br>
**判断**：必须为 `1`。

4. 人工确认自上次安全回滚后，没有 Helm、Jenkins、GitOps 把路由切换过，也没有
   客户端直接写 `192.168.100.18:9000`。
5. 对 local 中每个已有 bucket 先执行 E3，使用
   `SOURCE=old`、`TARGET=local`。任何 `>` 都表示 local 独有对象，必须先解释其
   来源，不能直接删除。

上述历史有一项无法证明，就按数据分叉处理，禁止正向 `--remove`。

1. 对 `old` 的 9 个 bucket 逐个执行操作卡 A 并填表。
2. 对 `old`、`local` 各执行一次操作卡 B。
3. 任一特殊功能、IAM 差异或陌生 bucket 存在时停止。

| bucket | old objects | old bytes | old policy | 特殊功能均未启用 |
|---|---:|---:|---|---|
| ex-data-annotation |  |  | public | [ ] |
| ex-deepidp-dps |  |  | private | [ ] |
| ex-dohb-df |  |  | private | [ ] |
| ex-dohb-dp |  |  | private | [ ] |
| ex-dohb-fs |  |  | private | [ ] |
| ex-dohb-ikb |  |  | private | [ ] |
| ex-dohb-infra |  |  | private | [ ] |
| inference-model |  |  | public | [ ] |
| ocr |  |  | public | [ ] |

## 6. 进入维护窗口

1. 执行操作卡 C，停止 9 个 Deployment。
2. 人工确认外部 writer 也已停止。
3. 再执行第 5 节 old-only 门禁的 F1-F3、StatefulSet 和历史漂移判断。
4. 对 `local` 中每个已有 bucket 再执行 E3，使用 `SOURCE=old`、
   `TARGET=local`。任何无法解释的 `>` 或 `!` 都必须停止 `--remove`。
5. 再对 `old` 的 9 个 bucket，以及 `local` 中已存在的 bucket 执行操作卡 A。
6. 再对 `old`、`local` 各执行一次操作卡 B。
7. 这一次的 bucket 清单、objects、bytes、policy 才是权威基线。

停写后仍变化，说明还有 writer，立即停止。

## 7. 迁移 9 个 bucket

每次只处理一个 bucket：

1. 明确 `SOURCE=old`、`TARGET=local`。
2. 执行操作卡 D。
3. 执行操作卡 E。
4. 当前 bucket 全部通过后才处理下一个。

9 个完成后，不要马上切路由。再对全部 9 个 bucket 执行一轮操作卡 E，做最终
全量复核：

| bucket | old objects | local objects | old bytes | local bytes | diff 无输出 | policy 一致 |
|---|---:|---:|---:|---:|---|---|
| ex-data-annotation |  |  |  |  | [ ] | [ ] |
| ex-deepidp-dps |  |  |  |  | [ ] | [ ] |
| ex-dohb-df |  |  |  |  | [ ] | [ ] |
| ex-dohb-dp |  |  |  |  | [ ] | [ ] |
| ex-dohb-fs |  |  |  |  | [ ] | [ ] |
| ex-dohb-ikb |  |  |  |  | [ ] | [ ] |
| ex-dohb-infra |  |  |  |  | [ ] | [ ] |
| inference-model |  |  |  |  | [ ] | [ ] |
| ocr |  |  |  |  | [ ] | [ ] |

## 8. 切换 minio-svc

### 8.1 删除 selector

~~~bash
kubectl -n private-huanglei patch service minio-svc --type=json -p='[{"op":"remove","path":"/spec/selector"}]'
~~~

**作用**：停止自动选择旧 Pod；Service、ClusterIP、NodePort 都保留。<br>
**判断**：必须显示 `service/minio-svc patched`。

### 8.2 设置本机 Endpoints

~~~bash
kubectl -n private-huanglei patch endpoints minio-svc --type=merge -p='{"subsets":[{"addresses":[{"ip":"192.168.100.18"}],"ports":[{"name":"minio-http","port":9000,"protocol":"TCP"},{"name":"console-port","port":9001,"protocol":"TCP"}]}]}'
~~~

**作用**：把 API、Console 后端改成本机。<br>
**判断**：必须显示 `endpoints/minio-svc patched`。

### 8.3 检查并处理残留 slice

先执行操作卡 F 的 F1 至 F3。新 slice 出现后，若旧 slice 仍在：

1. 从 `$RUN_DIR/slices-before.yaml` 找到旧 slice 名称。
2. F3 中确认它的 manager 为 `endpointslice-controller.k8s.io`。
3. 确认它只含快照中的旧 Pod IP，不含 `192.168.100.18`。
4. 只有三项同时匹配，才输入下面命令。

~~~bash
kubectl -n private-huanglei get endpointslice <OLD_SLICE> -o yaml
~~~

**作用**：删除前最后一次人工比对名称、manager、IP。<br>
**判断**：与快照任一处不同就停止。

~~~bash
kubectl -n private-huanglei delete endpointslice <OLD_SLICE>
~~~

**作用**：只删除已确认的旧 selector slice。<br>
**判断**：禁止按 label 批量删除；删除后重跑 F3，必须只剩本机 IP。

## 9. 验证新路由

1. 执行操作卡 F 的 F1 至 F5。
2. 执行操作卡 G。
3. 任一项失败，不得恢复业务。

## 10. 停旧 MinIO 并恢复业务

### 10.1 旧 MinIO 缩容到 0

~~~bash
kubectl -n private-huanglei scale statefulset/minio-sts --replicas=0
~~~

**作用**：停止旧 Pod，但保留 StatefulSet 和 PVC。<br>
**判断**：只有 F、G 全部通过后才能输入。

### 10.2 确认旧 Pod 消失、PVC 保留

~~~bash
kubectl -n private-huanglei get statefulset/minio-sts pvc/minio-data-pvc-minio-sts-0 pod/minio-sts-0
~~~

**作用**：同时检查旧计算和旧数据。<br>
**判断**：StatefulSet 为 `0`，PVC 为 `Bound`，Pod 为 `NotFound`。

执行操作卡 H，逐个恢复 9 个 Deployment。最后完成一次真实业务读写。
再执行 F1-F3，确认旧 Pod 消失后路由仍只指向本机。

迁移完成。不要删除旧 PVC、本机数据、Service 或 headless Service。

---

# 第五部分：恢复如初 local -> old

## 11. 先判断是否能自动回滚

| 状态 | 做法 |
|---|---|
| 还没切 Service | 不用反向同步，按快照恢复业务 |
| 已切 Service，但业务从未恢复 | 先按快照把旧 StatefulSet 恢复到 `1` 并等 Ready，再删除手工 Endpoints、恢复 selector、验路由，最后恢复业务 |
| 业务曾在本机运行 | 完整执行下面流程 |
| Helm、Jenkins、GitOps 曾改过路由 | 禁止 `--remove`，人工归并 |
| 无法证明唯一 writer | 禁止自动覆盖 |

只要业务曾恢复，就假定本机有新对象。

## 12. local-only 门禁

在停 writer **之前** 执行：

1. 操作卡 F 的 F1：selector 必须为空。
2. F2、F3：Endpoints 和全部 slice 只能是 `192.168.100.18`。
3. 输入下面命令，旧 StatefulSet 必须为 `0`。

~~~bash
kubectl -n private-huanglei get statefulset minio-sts -o jsonpath='{.spec.replicas}{"\n"}'
~~~

**作用**：确认旧 MinIO 在本机接管期间没有运行。<br>
**判断**：必须为 `0`。

还要人工确认从切换到现在没有 Helm、Jenkins、GitOps 发布恢复过旧路由。任一项
不能证明，就按“数据分叉”处理，禁止 `--remove`。

执行操作卡 C 的 C1-C3 停止所有 writer。停写后再次完整执行本节 local-only
门禁。前后两次都通过，才能继续。

## 13. 启动旧 MinIO

### 13.1 扩容

~~~bash
kubectl -n private-huanglei scale statefulset/minio-sts --replicas=1
~~~

**作用**：让旧 Pod 重新挂载保留的 PVC。<br>
**判断**：必须显示 `scaled`。

### 13.2 等待 Ready

~~~bash
kubectl -n private-huanglei rollout status statefulset/minio-sts --timeout=5m
~~~

**作用**：等待旧 MinIO 完整启动。<br>
**判断**：必须 rollout 成功；挂载错误、超时、CrashLoopBackOff 都停止。

旧 Pod 已重建，重新执行 4.1、4.2 配置 `old`、`local` alias。

### 13.3 重新列本机 bucket

~~~bash
kubectl -n private-huanglei exec minio-sts-0 -- mc ls local | tee "$RUN_DIR/local-buckets-before-rollback.txt"
~~~

**作用**：以回滚时的本机实际 bucket 清单为准。<br>
**判断**：必须是 9 个；不能复用正向迁移清单。

## 14. 反向同步

1. 对 `local`、`old` 的 9 个 bucket 都执行操作卡 A。
2. 对 `local`、`old` 各执行操作卡 B。
3. 明确 `SOURCE=local`、`TARGET=old`。
4. 逐 bucket 执行操作卡 D、E。
5. 9 个完成后，再对全部 9 个执行一轮 E。

任一数据、策略或 IAM 门禁失败，都不能切回旧路由。

## 15. 恢复旧路由

writer 此时必须仍为 `0`。

### 15.1 删除手工 Endpoints

~~~bash
kubectl -n private-huanglei delete endpoints minio-svc
~~~

**作用**：移除指向本机的手工 Endpoints，让 selector 控制器重新创建。<br>
**判断**：Service 会暂时无后端，这是维护窗口内的预期；业务未停时绝不能执行。

### 15.2 查看 selector 快照

~~~bash
cat "$RUN_DIR/selector-before.txt"
~~~

**作用**：读取原 selector。<br>
**判断**：当前环境必须正好为 `{"app":"minio"}`；不同或文件缺失就停止。

### 15.3 恢复 selector

仅当上一条正好匹配时输入：

~~~bash
kubectl -n private-huanglei patch service minio-svc --type=merge -p='{"spec":{"selector":{"app":"minio"}}}'
~~~

**作用**：让 Kubernetes 重新选择当前 `minio-sts-0`。<br>
**判断**：必须显示 `service/minio-svc patched`。

## 16. 回滚验收

1. 执行操作卡 F。Endpoints 和全部 slice 必须只含旧 Pod **当前** IP。
2. 执行操作卡 G。
3. 执行操作卡 H，按快照逐个恢复业务。
4. 完成一次真实业务读写。
5. 全部通过后再停止本机容器。

~~~bash
docker stop minio-private-huanglei
~~~

**作用**：恢复为只有 K8s MinIO 提供服务。<br>
**判断**：旧路由和业务未验证前禁止输入；这不会删除本机数据。

回滚完成后：

- `minio-sts` 恢复快照副本数。
- PVC 仍为 `Bound`。
- selector 与快照一致。
- Endpoints、EndpointSlice 只指向旧 Pod 当前 IP。
- 本机容器停止，但 `/home/huanglei/minio-data` 保留。
- `minio-svc-headless` 未修改。

---

# 附录 A：首次准备本机容器

真实实施时 Harbor 使用 HTTP，直接 `docker pull` 曾出现
`HTTP response to HTTPS client`。因此使用 `skopeo -> Docker archive -> docker load`。

## A.1 确认 skopeo

~~~bash
command -v skopeo
~~~

**作用**：确认镜像复制工具存在。<br>
**判断**：当前应输出 `/usr/bin/skopeo`；无输出就停止，先安装 `skopeo`。

## A.2 设置镜像名

~~~bash
export SOURCE_IMAGE="192.168.100.51:7000/master/infra-minio@sha256:93ad28652660ea8739f3d85b9393692e9ce59fdd2d4549b4cfa7d8f1d194dd0b"
~~~

**作用**：锁定 Harbor exact digest。<br>
**判断**：成功时无输出。

~~~bash
export LOCAL_IMAGE="infra-minio-private-huanglei:2022.4.9.1-x86"
~~~

**作用**：设置导入 Docker 后的本地名称。<br>
**判断**：成功时无输出。

## A.3 创建唯一 archive 路径

~~~bash
ARCHIVE="$(mktemp --tmpdir=/home/huanglei infra-minio.XXXXXX.tar)"
~~~

**作用**：在 `/home/huanglei` 创建唯一临时文件。<br>
**判断**：成功时无输出。

~~~bash
printf 'archive=%s\n' "$ARCHIVE"
~~~

**作用**：显示真实路径，避免后面操作错文件。<br>
**判断**：应类似 `/home/huanglei/infra-minio.A1b2C3.tar`。

## A.4 从 Harbor 复制

~~~bash
skopeo copy --src-tls-verify=false "docker://${SOURCE_IMAGE}" "docker-archive:${ARCHIVE}:${LOCAL_IMAGE}"
~~~

**作用**：允许访问 HTTP Harbor，把 exact digest 保存为 Docker archive。<br>
**判断**：必须看到 blob、config、manifest 全部完成；任一复制失败就停止。

若只有 `unauthorized`，交互登录：

~~~bash
skopeo login --tls-verify=false 192.168.100.51:7000
~~~

密码输入时屏幕不显示。不要使用 `--creds user:password`。登录后重试 A.4。
真实实施中匿名复制成功，没有读取或输出 Harbor 密码。

## A.5 确认并导入 archive

~~~bash
ls -lh "$ARCHIVE"
~~~

**作用**：确认文件已写入。<br>
**判断**：文件大小必须明显大于 `0`。

~~~bash
docker load --input "$ARCHIVE"
~~~

**作用**：把 archive 导入 Docker。<br>
**判断**：必须显示 `Loaded image: infra-minio-private-huanglei:2022.4.9.1-x86`。

~~~bash
docker image inspect "$LOCAL_IMAGE" --format 'id={{.Id}} architecture={{.Architecture}} os={{.Os}} entrypoint={{json .Config.Entrypoint}}'
~~~

**作用**：验证导入内容。<br>
**判断**：ID 必须为 `sha256:2ac5...a40`，架构 `amd64`、系统 `linux`。

## A.6 静默读取现有 MinIO 凭据

~~~bash
export MINIO_ROOT_USER="$(kubectl -n private-huanglei get statefulset minio-sts -o jsonpath='{.spec.template.spec.containers[?(@.name=="minio")].env[?(@.name=="MINIO_ROOT_USER")].value}')"
~~~

~~~bash
export MINIO_ROOT_PASSWORD="$(kubectl -n private-huanglei get statefulset minio-sts -o jsonpath='{.spec.template.spec.containers[?(@.name=="minio")].env[?(@.name=="MINIO_ROOT_PASSWORD")].value}')"
~~~

**作用**：把旧 MinIO 凭据放入当前 Shell，不打印值。<br>
**判断**：若 StatefulSet 改用 `secretKeyRef`，这两条会读不到值，停止并按实际 Secret
引用处理，不能猜。

~~~bash
printf 'user length=%s, password length=%s\n' "${#MINIO_ROOT_USER}" "${#MINIO_ROOT_PASSWORD}"
~~~

**作用**：只显示长度，不泄露内容。<br>
**判断**：两个数字都必须大于 `0`。

## A.7 创建数据目录和容器

~~~bash
mkdir -p /home/huanglei/minio-data
~~~

**作用**：创建 NVMe SSD 上的数据目录。<br>
**判断**：权限错误或只读文件系统就停止。

下面是全文唯一一条长命令。端口、磁盘、资源限制和镜像必须在创建容器时一起给出：

~~~bash
docker run -d --name minio-private-huanglei --restart unless-stopped --cpus 2 --memory 1000m -p 192.168.100.18:9000:9000 -p 192.168.100.18:9001:9001 -v /home/huanglei/minio-data:/data -e MINIO_ROOT_USER -e MINIO_ROOT_PASSWORD "$LOCAL_IMAGE" server /data --console-address :9001
~~~

- `-d`：后台运行。
- `--restart unless-stopped`：机器重启后自动启动。
- `--cpus 2 --memory 1000m`：沿用旧 MinIO 限制。
- 两个 `-p`：绑定本机固定 IP。
- `-v`：把 SSD 目录挂到容器 `/data`。
- 两个 `-e`：传递 Shell 变量，不把明文写进命令。

**判断**：成功时输出容器 ID；端口冲突、同名容器或权限错误都停止。

## A.8 清理临时值

~~~bash
unset MINIO_ROOT_USER MINIO_ROOT_PASSWORD
~~~

**作用**：从当前 Shell 清除 MinIO 凭据变量。<br>
**判断**：成功时无输出。

~~~bash
rm -- "$ARCHIVE"
~~~

**作用**：镜像已导入后删除临时 archive。<br>
**判断**：只删除 `printf` 显示并经 `ls -lh` 验证过的那个文件。

~~~bash
unset ARCHIVE SOURCE_IMAGE LOCAL_IMAGE
~~~

**作用**：清除镜像临时变量。<br>
**判断**：成功时无输出；然后回到第 3 节验证容器。

---

# 附录 B：重复练习与异常

## 网络访问检查

在一台**不应访问 MinIO 的主机**上测试本机 API：

~~~bash
curl -sS --connect-timeout 3 http://192.168.100.18:9000/minio/health/live
~~~

**作用**：检查未授权主机能否访问 MinIO API。<br>
**判断**：应连接失败；若返回健康响应，先修主机防火墙或网络 ACL，再迁移。

还要用同样方法检查 `9001`、`192.168.100.51:26649` 和
`192.168.100.51:9836`。不要在本机或 Kubernetes 节点上做这个“未授权主机”
测试，它们本来就需要访问。

## 多次练习

每次使用新目录：`attempt-01`、`attempt-02`、`attempt-03`。

开始前先写下：

~~~text
唯一真相源：old / local / 无法确认
~~~

- 完整回滚后，真相源应为 `old`，下一次方向为 `old -> local`。
- 迁移后尚未回滚，真相源为 `local`，不能再次用 old 覆盖它。
- 无法确认时保留两边数据，禁止 `--remove`。

不要为了“从空白开始”删除任何一边。保留旧 PVC 和本机目录，才能多次练习。

## EndpointSlice 同时出现新旧 IP

业务保持 `0`。先用 F3 看名称、manager、IP，再与
`$RUN_DIR/slices-before.yaml` 比对。只允许删除精确匹配旧快照的旧 slice，禁止按
label 批量删除。

## Helm、Jenkins、GitOps 覆盖 live 修改

本文只做 live override，没有修改 `infra-release`。一旦发布工具恢复过旧路由，
两边都可能有新数据。立即停写，禁止任一方向使用 `--remove`，人工归并。

## mc diff 无输出不代表逐字节一致

它只比较对象名、大小和时间。本文再比较 objects、bytes 和 policy，适合这次普通
迁移，但不替代 checksum。

## 为什么保留 headless Service

`minio-sts.spec.serviceName` 依赖 `minio-svc-headless` 提供 StatefulSet 网络身份。
它不是业务流量切换对象，删除后会破坏回滚。

## 最后一条规则

命令显示成功，不等于迁移成功。objects、bytes、`mc diff`、policy、IAM、Service
路由、写读删全部通过后，业务才能恢复。
