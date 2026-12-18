# 本机 SSD MinIO 替代 K8s MinIO：人工 + Agent KISS 指南

> 一次只执行一个 bash 代码块。执行后先看“判断”，通过后再继续。
>
> 本文不写死 namespace、IP、资源名、bucket、镜像或副本数。每次操作都以现场检查结果为准。
>
> **只用于可信、隔离的开发网络。** 本文使用 HTTP，root 凭据会以明文经过局域网。主机防火墙或 ACL 必须只允许 Kubernetes 节点和可信管理机访问 MinIO 端口及 NodePort。生产环境必须另做 TLS、最小权限账号和高可用方案。

首次迁移只按第 3 到第 10 节执行。第 11 节是回滚手册，真正回滚时再打开。

## 1. 先理解目标

MinIO 是保存文件的服务：

- bucket：装文件的箱子。
- object：箱子中的文件。
- K8s Service：业务一直使用的固定地址。
- Endpoints：Service 后面真正接收请求的地址。
- PVC：旧 MinIO 的磁盘。

本次只改变 Service 后面的地址：

~~~text
迁移前：业务 -> K8s Service -> 旧 MinIO Pod -> 旧 PVC
迁移后：业务 -> K8s Service -> 本机 MinIO -> 本机 SSD
~~~

安全顺序只有一条：

~~~text
停写 -> 同步 -> 比较 -> 切路由 -> 验证 -> 恢复业务
~~~

正向迁移固定为 old 到 local。完整回滚固定为 local 到 old。正向迁移不使用 mc mirror --remove；完整回滚只有通过 local-only 门禁后才使用它传播删除。

## 2. 本文只支持简单场景

以下条件必须全部成立：

- 旧 MinIO 是单节点、单副本 StatefulSet。
- 所有写 MinIO 的程序都能停止。
- bucket 没有 versioning、Object Lock、lifecycle 或 replication。
- 没有需要迁移的自定义 user、group、service account 或 IAM policy。
- 迁移期间没有 Helm、Jenkins 或 GitOps 修改同一 Service 或 writer 副本。
- 没有 HPA、KEDA 或其他 reconciler 自动扩容 writer；如果有，必须先暂停。
- 本机固定 IP 能从 Kubernetes Pod 访问。
- 原 Endpoints 恰好只有一个 subset；其中只有旧 Pod 地址，端口也已全部确认。
- 业务 writer 都由 Deployment 管理；Job、CronJob 和集群外程序已确认不是 writer，或能单独停止。
- writer 只读写 object，不创建或删除整个 bucket，也不修改 bucket 策略。

任一项不成立或无法确认，停止。不要在这份入门指南上增加复杂补丁。

永远不要删除旧 StatefulSet、旧 PVC、它依赖的 headless Service、本机数据目录。

## 3. 先让 Agent 做只读检查

你只负责实际部署。开始前，让 Agent 返回一份检查报告，并创建全新的运行快照目录。

报告必须明确写出：

- 当前 Kubernetes context 和 namespace。
- 旧 MinIO StatefulSet、Pod、PVC、Service 都健康。
- Service、Endpoints、全部 EndpointSlice 目前只指向旧 MinIO。
- 本机目录位于 SSD，可用空间足够保存全部对象并留有增长空间。
- 本机 IP 固定，Pod 能访问它，API 和 Console 端口可用。
- MinIO API 监听端口和 Service API 端口分别是多少。
- 与旧 MinIO 相同的 exact image，格式为 repository@sha256:digest。
- 本机容器使用的 CPU 和内存上限。
- MinIO 凭据来源已确认，但报告中没有明文密码。
- 全部 writer 及其原副本数；Job、CronJob、HPA、KEDA、GitOps 和集群外 writer 也已检查。
- 实时 bucket 清单、objects、bytes、public/private 策略。
- 不存在第 2 节列出的高级功能。
- 唯一真相源是 old；local 没有无法解释的独有数据。

快照目录至少保存：

- 本次非敏感变量文件：run.env。
- Service 原 selector 的恢复 patch：selector-restore.json。内容只能是 {"spec":{"selector":<原非空 selector>}}，并已通过 server dry-run。
- Service、Endpoints、EndpointSlice 原 YAML。
- Kubernetes context、namespace 和 Service UID。
- 旧 MinIO 原副本数。
- 每个 writer 的原副本数。
- bucket、objects、bytes、策略的停写前记录。

缺一项就不要开始。

## 4. 加载本次变量

Agent 创建的 run.env 只能包含下列变量的 export 行，不能包含密码、token、命令替换或其他命令：

~~~text
EXPECTED_CONTEXT
EXPECTED_SERVICE_UID
NS
MINIO_STATEFULSET
MINIO_SERVICE
LOCAL_IP
DATA_DIR
LOCAL_CONTAINER
SOURCE_IMAGE
REGISTRY_HOST
API_PORT
SERVICE_API_PORT
CONSOLE_PORT
CPU_LIMIT
MEMORY_LIMIT
RUN_DIR
MINIO_POD
~~~

先记住 Agent 提供的绝对路径：

~~~bash
export RUN_FILE='<absolute path to run.env>'
~~~

作用：选择本次变量文件。判断：尖括号必须替换，且每次尝试使用新的文件。

~~~bash
sed -n '1,200p' "$RUN_FILE"
~~~

作用：加载前显示全部非敏感变量。判断：只能看到上面列出的 export 行；不得有空值、占位符或密码。

~~~bash
source "$RUN_FILE"
~~~

作用：把现场值加载到当前 Shell。判断：成功时没有输出。

~~~bash
realpath "$RUN_FILE"
~~~

作用：显示实际加载的变量文件路径。判断：先记住输出。

~~~bash
realpath "$RUN_DIR/run.env"
~~~

作用：显示本次快照应使用的变量文件。判断：必须与上一条输出逐字相同。

~~~bash
kubectl config current-context
~~~

作用：显示当前集群。判断：必须与 run.env 中的 EXPECTED_CONTEXT 逐字相同。

~~~bash
kubectl -n "$NS" get service "$MINIO_SERVICE" -o jsonpath='{.metadata.uid}{"\n"}'
~~~

作用：显示当前 Service UID。判断：必须与 run.env 中的 EXPECTED_SERVICE_UID 逐字相同。

~~~bash
set -u
~~~

作用：后面误用未定义变量时让 Shell 报错。判断：成功时没有输出。

中途换终端会丢失这些变量。换终端后，重新执行本节，再从中断处继续。

## 5. 启动本机 MinIO

先看同名容器是否已经存在：

~~~bash
docker ps -a --filter "name=^/$LOCAL_CONTAINER$" --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
~~~

作用：区分首次部署和重复练习。判断：无输出时继续创建；状态为 Up 时跳到 5.5；状态为 Exited 且 Agent 确认镜像、端口、挂载都正确时执行下一条；其他情况停止。

~~~bash
docker start "$LOCAL_CONTAINER"
~~~

作用：重新启动回滚后保留的正确容器。判断：输出容器名，然后跳到 5.5。首次部署没有同名容器时不要执行。

### 5.1 准备 SSD 目录

~~~bash
mkdir -p "$DATA_DIR"
~~~

作用：创建数据目录；已有目录不会被清空。判断：成功时没有输出。

~~~bash
findmnt -T "$DATA_DIR"
~~~

作用：显示这个目录实际落在哪个磁盘分区。判断：必须与 Agent 报告中的 SSD 分区一致。

### 5.2 拉取 exact image

~~~bash
docker pull "$SOURCE_IMAGE"
~~~

作用：按 digest 拉取准确镜像，不依赖可变 tag。判断：输出结尾必须显示成功拉取该 digest。

如果出现 unauthorized，只执行交互式登录，不要把密码写进命令：

~~~bash
docker login "$REGISTRY_HOST"
~~~

作用：交互输入 registry 用户名和密码。判断：显示 Login Succeeded 后重试 docker pull。

如果出现 HTTP/HTTPS、证书或网络错误，停止并让 Agent 处理 registry 配置，不要临时关闭整台机器的安全检查。

### 5.3 输入旧 MinIO 凭据

凭据必须与旧 MinIO 相同。用户名输入时可见：

~~~bash
read -rp 'MinIO user: ' MINIO_ROOT_USER
~~~

密码输入时不可见：

~~~bash
read -rsp 'MinIO password: ' MINIO_ROOT_PASSWORD
~~~

让下一行提示符回到正常位置：

~~~bash
printf '\n'
~~~

把两项提供给下一条 docker 命令：

~~~bash
export MINIO_ROOT_USER
~~~

~~~bash
export MINIO_ROOT_PASSWORD
~~~

这五条命令的作用是把凭据短暂放进当前 Shell。密码输入时屏幕不显示字符是正常现象。最后只检查是否非空，不显示内容：

~~~bash
printf 'user_length=%s password_length=%s\n' "${#MINIO_ROOT_USER}" "${#MINIO_ROOT_PASSWORD}"
~~~

判断：两个长度都必须大于 0；这里不会显示凭据内容。

### 5.4 创建容器

~~~bash
docker run -d --name "$LOCAL_CONTAINER" --restart unless-stopped --cpus "$CPU_LIMIT" --memory "$MEMORY_LIMIT" -p "$LOCAL_IP:$API_PORT:$API_PORT" -p "$LOCAL_IP:$CONSOLE_PORT:$CONSOLE_PORT" -v "$DATA_DIR:/data" -e MINIO_ROOT_USER -e MINIO_ROOT_PASSWORD "$SOURCE_IMAGE" server /data --address ":$API_PORT" --console-address ":$CONSOLE_PORT"
~~~

作用：启动 MinIO，把数据写入 SSD，并只绑定指定 IP 和端口。判断：成功时输出一串容器 ID；报端口冲突、同名容器或权限错误就停止。

立刻从当前 Shell 清掉凭据：

~~~bash
unset MINIO_ROOT_USER MINIO_ROOT_PASSWORD
~~~

### 5.5 验证容器

~~~bash
docker ps --filter "name=^/$LOCAL_CONTAINER$" --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
~~~

作用：确认正在运行的是指定容器。判断：只出现这一行，状态为 Up，IP 和两个端口正确。

~~~bash
docker inspect "$LOCAL_CONTAINER" --format 'image={{.Config.Image}} restart={{.HostConfig.RestartPolicy.Name}} nano_cpus={{.HostConfig.NanoCpus}} memory_bytes={{.HostConfig.Memory}} mounts={{range .Mounts}}{{.Source}}:{{.Destination}} {{end}}'
~~~

作用：检查镜像、重启策略、资源上限和数据挂载。判断：image 等于 SOURCE_IMAGE，restart 为 unless-stopped，CPU 和内存等于 Agent 给出的限制，DATA_DIR 挂到 /data。

~~~bash
curl -sS -o /dev/null -w '%{http_code}\n' "http://$LOCAL_IP:$API_PORT/minio/health/live"
~~~

作用：检查本机 MinIO API。判断：必须输出 200。

## 6. 连接 old 和 local

下面命令使用旧 Pod 自带的 mc。密码来自 Pod 环境，不会显示在文档或输出中。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- env API_PORT="$API_PORT" sh -c 'mc alias set old "http://127.0.0.1:$API_PORT" "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

作用：把旧 MinIO 命名为 old。判断：输出 Added old successfully。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- env LOCAL_IP="$LOCAL_IP" API_PORT="$API_PORT" sh -c 'mc alias set local "http://$LOCAL_IP:$API_PORT" "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

作用：把本机 MinIO 命名为 local。判断：输出 Added local successfully。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc ls old
~~~

作用：实时列出源 bucket。判断：应与 Agent 报告一致；多一个、少一个都停止。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc ls local
~~~

作用：查看目标是否已有数据。判断：出现陌生 bucket 时停止，不能直接覆盖或删除。

## 7. 停止所有 writer

Agent 会给出 writer 名称和原副本数。对每个 writer 重复下面三条。

~~~bash
export WRITER='<one writer Deployment>'
~~~

作用：选择一个 writer。判断：名称必须来自 Agent 的清单。

~~~bash
kubectl -n "$NS" scale deployment "$WRITER" --replicas=0
~~~

作用：停止这个 writer。判断：输出 scaled。

~~~bash
kubectl -n "$NS" get deployment "$WRITER"
~~~

作用：查看停止结果。判断：READY 和 AVAILABLE 都应为 0。

全部执行后暂停。让 Agent 再次确认：

- writer Pod 已全部消失。
- 没有 autoscaler 或 reconciler 把 writer 重新扩容；Agent 持续监控到业务恢复。
- Job、CronJob 和集群外 writer 都已停止。
- Service 仍只指向 old。
- bucket 清单、objects、bytes、策略不再变化。

任何数据仍变化，说明还有 writer，不能迁移。

## 8. 逐 bucket 迁移

对 Agent 停写后给出的每个 bucket，完整重复本节。一次只处理一个。

~~~bash
export BUCKET='<one bucket name>'
~~~

作用：选择当前 bucket。判断：名称必须来自停写后的清单。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous get "old/$BUCKET"
~~~

作用：读取源的匿名访问策略。判断：记录 public 或 private；出现其他策略就停止。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc du --json "old/$BUCKET"
~~~

作用：读取源的 objects 和 size。判断：记录两个数字。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc mb --ignore-existing "local/$BUCKET"
~~~

作用：在 local 创建同名 bucket；已存在时不报错。判断：没有权限或连接错误就停止。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc mirror --overwrite "old/$BUCKET" "local/$BUCKET"
~~~

作用：从 old 复制到 local，并覆盖同名旧对象；不会删除 local 独有对象。判断：命令必须成功结束。

源策略是 public 时执行：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous set public "local/$BUCKET"
~~~

源策略是 private 时执行：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous set private "local/$BUCKET"
~~~

作用：让 local 使用与 old 相同的匿名访问策略。判断：只执行与源策略相符的一条，并确认命令成功。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc du --json "local/$BUCKET"
~~~

作用：读取目标的 objects 和 size。判断：必须与源完全相同。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc diff "old/$BUCKET" "local/$BUCKET"
~~~

作用：比较对象名、大小和时间。判断：必须没有输出；任何符号都表示仍有差异。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous get "local/$BUCKET"
~~~

作用：复查目标策略。判断：必须与源一致。

所有 bucket 都通过后，让 Agent 再做一次全量 objects、bytes、diff 和策略复核。未全部通过，不能切路由。

## 9. 把 Service 切到本机

此时 writer 必须仍为 0。

~~~bash
kubectl -n "$NS" patch service "$MINIO_SERVICE" --type=json -p='[{"op":"remove","path":"/spec/selector"}]'
~~~

作用：让 Service 不再自动选择旧 Pod；Service、ClusterIP 和 NodePort 都保留。判断：输出 patched。

~~~bash
kubectl -n "$NS" patch endpoints "$MINIO_SERVICE" --type=json -p="[{\"op\":\"replace\",\"path\":\"/subsets/0/addresses\",\"value\":[{\"ip\":\"$LOCAL_IP\"}]}]"
~~~

作用：只把现有 Endpoints 地址改成本机，原端口名和端口不变。判断：输出 patched。

~~~bash
kubectl -n "$NS" get service "$MINIO_SERVICE" -o wide
~~~

作用：检查 Service 本身。判断：SELECTOR 应为空，ClusterIP 和 NodePort 应与快照相同。

~~~bash
kubectl -n "$NS" get endpoints "$MINIO_SERVICE" -o wide
~~~

作用：检查旧式 Endpoints。判断：只能出现 LOCAL_IP。

~~~bash
kubectl -n "$NS" get endpointslice -l "kubernetes.io/service-name=$MINIO_SERVICE" -o wide
~~~

作用：检查实际转发使用的全部 EndpointSlice。判断：只能出现 LOCAL_IP。

如果同时出现新旧地址，writer 保持为 0。Agent 必须把当前结果与切换前快照比较，只能选择“名称来自旧快照、manager 与旧快照相同、地址只有旧 Pod IP、完全不含 LOCAL_IP”的单个残留 slice。然后由你执行：

~~~bash
export STALE_SLICE='<exact stale EndpointSlice name>'
~~~

作用：选择 Agent 确认的一个残留 slice。判断：不得自行猜名称，也不得填写 label。

~~~bash
kubectl -n "$NS" get endpointslice "$STALE_SLICE" -o yaml
~~~

作用：删除前最后查看名称、manager 和地址。判断：Agent 再次确认它只含旧 Pod IP，不含 LOCAL_IP。

~~~bash
kubectl -n "$NS" delete endpointslice "$STALE_SLICE"
~~~

作用：只删除这一个旧路由残留。判断：输出 deleted；重新执行本节的 EndpointSlice 列表命令后，只能剩 LOCAL_IP。禁止按 label 批量删除。

## 10. 验证后恢复业务

先从 Pod 按业务 Service 地址连接：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- env SERVICE_NAME="$MINIO_SERVICE" SERVICE_API_PORT="$SERVICE_API_PORT" sh -c 'mc alias set via-service "http://$SERVICE_NAME:$SERVICE_API_PORT" "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"'
~~~

作用：模拟业务通过 Service 访问。判断：输出 Added via-service successfully。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc ls via-service
~~~

作用：列出切换后的 bucket。判断：清单必须与 old 一致。

选择 Agent 批准用于测试的 private bucket：

~~~bash
export SMOKE_BUCKET='<approved private bucket>'
~~~

作用：选择只用于临时写读删的 bucket。判断：名称必须由 Agent 批准，不能使用重要只读 bucket。

~~~bash
export SMOKE_KEY="__minio_migration_check__/$(date +%s%N)-$RANDOM-$RANDOM-hostname.txt"
~~~

作用：生成不会与业务对象重名的临时 key。判断：没有输出。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc stat "via-service/$SMOKE_BUCKET/$SMOKE_KEY"
~~~

作用：写入前确认 key 不存在。判断：必须显示 not exist 或 Unable to stat；如果显示对象详情，重新生成 SMOKE_KEY。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc cp /etc/hostname "via-service/$SMOKE_BUCKET/$SMOKE_KEY"
~~~

作用：通过 Service 写入临时对象。判断：上传成功。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc cat "via-service/$SMOKE_BUCKET/$SMOKE_KEY"
~~~

作用：读回临时对象。判断：能看到一行 Pod hostname。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc rm "via-service/$SMOKE_BUCKET/$SMOKE_KEY"
~~~

作用：删除临时对象。判断：输出 Removed。

让 Agent 检查 health、全部 bucket、策略、Endpoints、EndpointSlice、ClusterIP 和现有 NodePort。全部通过后才停止旧 MinIO：

~~~bash
kubectl -n "$NS" scale statefulset "$MINIO_STATEFULSET" --replicas=0
~~~

作用：停止旧 Pod，但保留 StatefulSet 和 PVC。判断：输出 scaled；Agent 必须确认 PVC 仍为 Bound。

最后按快照逐个恢复 writer。每个 writer 都使用自己的原副本数：

~~~bash
export WRITER='<one writer Deployment>'
~~~

~~~bash
export WRITER_REPLICAS='<its original replicas>'
~~~

作用：选择一个 writer 及其快照副本数。判断：两个值必须来自同一行快照，不能统一猜成一个数字。

~~~bash
kubectl -n "$NS" scale deployment "$WRITER" --replicas="$WRITER_REPLICAS"
~~~

作用：恢复一个 writer。判断：输出 scaled。

~~~bash
kubectl -n "$NS" rollout status deployment "$WRITER" --timeout=5m
~~~

作用：等待这个 writer 真正就绪。判断：显示 successfully rolled out 后再恢复下一个。

全部恢复后，完成一次真实业务读写。迁移结束。

## 11. 恢复如初

先判断业务是否已经在 local 上写过：

- writer 从未恢复：不需要反向同步，直接从 11.2 开始。
- writer 已恢复或无法确认：必须执行 11.1，不能假设 old 仍是最新数据。

### 11.1 有新数据时，先反向同步

按第 7 节再次停止全部 writer，并让 Agent 确认 local 是唯一真相源。然后启动旧 MinIO，副本数必须使用快照值：

~~~bash
export OLD_MINIO_REPLICAS='<original replicas from snapshot>'
~~~

作用：读取旧 MinIO 原副本数。判断：本文只支持快照值为 1。

~~~bash
kubectl -n "$NS" scale statefulset "$MINIO_STATEFULSET" --replicas="$OLD_MINIO_REPLICAS"
~~~

作用：重新挂载旧 PVC。判断：输出 scaled。

~~~bash
kubectl -n "$NS" rollout status statefulset "$MINIO_STATEFULSET" --timeout=5m
~~~

作用：等待旧 MinIO 可用。判断：显示 successfully rolled out。

重新执行第 6 节两条 alias 命令。然后对 local 的每个 bucket 重复：

执行第一个 bucket 前，先对清单中的每个 writer 重跑第 7 节 get deployment 命令；READY 和 AVAILABLE 必须都是 0。再检查路由：

~~~bash
kubectl -n "$NS" get service "$MINIO_SERVICE" -o jsonpath='{.spec.selector}{"\n"}'
~~~

作用：确认 Service 仍没有 selector。判断：必须为空。

~~~bash
kubectl -n "$NS" get endpoints "$MINIO_SERVICE" -o wide
~~~

作用：确认客户端路由仍在 local。判断：只能出现 LOCAL_IP。

~~~bash
kubectl -n "$NS" get endpointslice -l "kubernetes.io/service-name=$MINIO_SERVICE" -o wide
~~~

作用：检查全部路由记录。判断：只能出现 LOCAL_IP。

Agent 必须持续确认 Helm、Jenkins、GitOps 没有改路由，旧 MinIO 在本机接管期间没有对外接收写入。任一项变化，禁止执行 --remove。

~~~bash
export BUCKET='<one bucket name from local>'
~~~

作用：选择 local 的一个 bucket。判断：名称必须来自回滚时的实时清单。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc mb --ignore-existing "old/$BUCKET"
~~~

作用：确保 old 有同名 bucket。判断：没有权限或连接错误就停止。

**警告：下一条命令中的 --remove 会删除 old 独有对象。只有 writer 已全部停止、Service 只指向 local、旧 MinIO 在接管期间没有接受写入，并且 Agent 已确认 local 是唯一真相源时才能执行。**

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc mirror --overwrite --remove "local/$BUCKET" "old/$BUCKET"
~~~

作用：把 local 的新增、修改和删除完整同步回 old。判断：命令必须成功结束；方向不能交换。

local 策略为 public 时执行：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous set public "old/$BUCKET"
~~~

local 策略为 private 时执行：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc anonymous set private "old/$BUCKET"
~~~

作用：让 old 恢复 local 的匿名访问策略。判断：只执行与 local 策略相符的一条，并确认命令成功。然后比较：

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc du --json "old/$BUCKET"
~~~

作用：检查 old 的 objects 和 size。判断：必须与 local 相同。

~~~bash
kubectl -n "$NS" exec "$MINIO_POD" -- mc diff "local/$BUCKET" "old/$BUCKET"
~~~

作用：确认反向同步结果。判断：必须没有输出。

全部 bucket 通过后再继续。

### 11.2 恢复旧路由

如果旧 MinIO 还没启动，先按 11.1 的启动命令恢复它。writer 此时必须为 0。

~~~bash
kubectl -n "$NS" delete endpoints "$MINIO_SERVICE"
~~~

作用：删除指向本机的手工 Endpoints。判断：输出 deleted；短暂无后端是维护窗口内的预期。

~~~bash
kubectl -n "$NS" patch service "$MINIO_SERVICE" --type=merge --patch-file "$RUN_DIR/selector-restore.json"
~~~

作用：按快照恢复原 selector，让 Kubernetes 重新选择旧 Pod。判断：输出 patched。

~~~bash
kubectl -n "$NS" get endpoints "$MINIO_SERVICE" -o wide
~~~

作用：检查旧路由。判断：只能出现旧 Pod 当前 IP。

~~~bash
kubectl -n "$NS" get endpointslice -l "kubernetes.io/service-name=$MINIO_SERVICE" -o wide
~~~

作用：检查全部 EndpointSlice。判断：只能出现旧 Pod 当前 IP。

如果 LOCAL_IP 仍残留，writer 保持为 0。Agent 必须确认所选 slice 只含 LOCAL_IP、不含旧 Pod IP，并且属于刚删除的手工 Endpoints。然后执行：

~~~bash
export STALE_SLICE='<exact stale EndpointSlice name>'
~~~

作用：选择 Agent 确认的一个本机路由残留。判断：不得自行猜名称，也不得填写 label。

~~~bash
kubectl -n "$NS" get endpointslice "$STALE_SLICE" -o yaml
~~~

作用：删除前最后查看名称、manager 和地址。判断：Agent 再次确认它只含 LOCAL_IP，不含旧 Pod IP。

~~~bash
kubectl -n "$NS" delete endpointslice "$STALE_SLICE"
~~~

作用：只删除这一个本机路由残留。判断：输出 deleted；重新检查全部 EndpointSlice，直到只剩旧 Pod 当前 IP。禁止按 label 批量删除。

让 Agent 重做第 10 节的 Service、写、读、删和 NodePort 验证。全部通过后，按快照恢复 writer。

最后可以停止本机容器：

~~~bash
docker stop "$LOCAL_CONTAINER"
~~~

作用：恢复为只有 K8s MinIO 提供服务。判断：必须在旧路由和业务验证成功后执行。

不要删除本机容器、DATA_DIR、旧 PVC 或任何 MinIO Kubernetes 资源。它们是下一次练习和故障恢复的保险。

## 12. 多次练习只记三条

1. 每次使用新的 RUN_DIR，永远不覆盖旧快照。
2. 完成正向迁移后，唯一真相源是 local；完成完整回滚后，唯一真相源才回到 old。
3. 两边都可能有新数据、状态不清楚或 diff 有输出时，停止。保留两边，不要擅自使用 --remove；只有第 11.1 节的 local-only 门禁通过后才能使用。

命令成功只代表命令执行了。数据比较、路由、写读删和业务验证全部通过，才代表迁移或回滚完成。curl --fail-with-body --silent --show-error --request POST --form 'files=@/home/huanglei/company-work/dps-core/tests/cache/datasets/document-parse/1.0/1.0.0/samples/pdf_1p_31c5818b1350/single_page_samples_123.pdf' --form 'spec_template_ids=1' http://127.0.0.1:22041/parse/isolation/task/create
