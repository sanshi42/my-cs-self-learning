# Grafana Dashboard 分层模板

本文给出服务级 Dashboard 的固定结构和最小验收标准。它固定要回答的问题，
不固定项目的指标名称。应用 SLI、队列、业务阶段和外部依赖仍需根据真实调用链选择。

指标设计和接入流程见[可观测性最佳实践](./可观测性最佳实践.md)。

## 使用方式

Dashboard 按三个逻辑层组织：

1. 服务总览（Service Overview）
2. 业务负载与系统容量（Workload & Capacity）
3. 依赖与故障定位（Dependencies & Drilldown）

Panel 较少、变量和时间范围一致时，优先在同一个 Dashboard 中建立三个 Row。
遇到以下情况再拆成互相链接的 Dashboard：

- 单个 Row 超过 8 个 Panel；
- 整个 Dashboard 超过 24 个 Panel；
- 不同内容需要独立变量、时间范围或访问权限；
- 初始查询明显变慢；
- 内容面向不同使用者，放在一起反而不容易判断。

`8/24` 是本模板的默认可读性和查询预算，不是 Grafana 的产品硬限制。确需例外时，
应记录原因、加载时间和 review 结论。

拆分后应在 Dashboard link 中保留变量和时间范围。服务总览始终是默认入口。

## 必选骨架和条件模块

模板不是把所有 Panel 强制复制到每个项目。

| 类型 | 使用规则 | 示例 |
| --- | --- | --- |
| 必选骨架 | 每个服务都要回答，缺失时必须说明原因 | 采集健康、流量、成功 SLI、P95、样本数、CPU、内存、restart |
| 条件模块 | 调用链中真实存在时才加入 | 任务队列、Worker、业务阶段、OCR、数据库、缓存、对象存储 |

不为不存在的队列或依赖制造占位 Panel。条件模块过多时，按 Panel 预算拆分或链接下钻页。

## Dashboard 元数据

创建 Dashboard 前先填写以下信息：

| 字段 | 要求 |
| --- | --- |
| 标题 | 写清应用或 workload 和用途，不使用“系统监控”一类泛化名称 |
| UID | 稳定、可预测，迁移环境时保持一致 |
| Owner | 能确认指标和阈值含义的团队或维护者 |
| 适用范围 | 环境、集群、namespace、应用或 workload |
| 数据源 | 数据源变量及其类型，不在 Panel 中混用无法迁移的 UID |
| 默认时间 | 日常运行默认最近 `1h` |
| 刷新周期 | 不快于 scrape interval；`15s` 抓取可使用 `30s` 刷新 |
| Source of truth | 仓库中的 Dashboard JSON 路径和部署方式 |
| 最近复核时间 | 最近一次核对 PromQL、单位和运行结果的日期 |

## 变量

变量按范围逐级收窄：

```text
环境或集群 -> namespace -> 应用或 workload -> service -> pod
```

| 变量 | 规则 |
| --- | --- |
| 数据源 | 可以隐藏，但所有 Panel 必须引用同一变量，不能部分使用硬编码 UID |
| 环境或集群 | 多环境数据源必须提供；单环境部署可以使用受控常量 |
| namespace | 只列出当前应用允许选择的 namespace |
| 应用或 workload | 服务级 Dashboard 的主要选择器，默认单选 |
| service | 可以由应用选择自动推导；多服务应用不能让一个全局 service 导致部分 Panel 消失 |
| pod | 仅用于下钻，可以多选；业务总览默认聚合所有目标 Pod |

不要默认跨 namespace、跨应用使用 `All`。Dashboard link 应设置 `includeVars` 和
`keepTime`，避免跳转后丢失现场。

## Panel 契约

每个 Panel 在模板或项目指标文档中记录以下契约。Grafana description 只保留读者
理解数值所需的简要信息。

| 字段 | 需要写清的内容 |
| --- | --- |
| 问题 | 这张 Panel 只回答哪一个问题 |
| 边界 | 统计对象、采集视角，以及不能从该 Panel 外推的结论 |
| 必选性 | 必选骨架，还是满足什么条件时启用 |
| 指标 | metric 名称、Counter/Gauge/Histogram 类型 |
| 查询模式 | 使用 `rate()`、`increase()`、直接值或 `histogram_quantile()` |
| 范围 | 环境、应用、service、status 等 selector |
| 粒度 | 请求、任务、页面、业务阶段或依赖调用 |
| 单位 | 指标、代码记录值、bucket 和 Grafana unit 使用同一单位 |
| 时间 | `$__rate_interval`、`$__range` 或有明确理由的固定窗口 |
| 样本 | 分位数和比例使用的同窗口样本数 |
| 阈值 | SLO、资源边界、容量结论或运行策略，以及来源 |
| 空数据 | `0`、`No data`、`Target down`、`Query error` 的表现 |
| 展示 | legend、颜色、变量、下钻链接 |
| 验收 | 如何制造成功、失败、无流量和采集失败来验证结果 |

## 服务总览

服务总览放在页面顶部，用最少的 Panel 回答“现在是否正常、证据是否可信”。

| Panel | 必选性 | 回答的问题 | 查询模式 | 单位和窗口 | 关键约束 |
| --- | --- | --- | --- | --- | --- |
| 采集目标 | 必选 | 预期 target 是否都在被抓取 | `sum(up)` 对照期望副本或 endpoint 数 | `正常/预期`，当前值 | `count(up)` 只包含已发现 target；不能用 `max(up)` 掩盖部分异常 |
| 流量或业务吞吐 | 必选 | 当前是否有请求或任务完成 | Counter 的 `rate(...[$__rate_interval])` | req/s、task/s | 健康检查、自抓取、创建请求和高频轮询按业务语义拆分 |
| 成功 SLI | 必选 | 有效请求或任务中有多少成功 | `good / valid` | 百分比，趋势和当前值 | 写清分子、分母；分母为零时显示 `No data` |
| 错误或非成功结果 | 必选 | 失败集中在哪类结果 | Counter 按受控 status 分类 | 次数或速率 | 分类互斥，避免 failed 同时落入两条 legend |
| 延迟 P95 | 必选 | 典型慢请求或慢任务是否变差 | 对 Histogram bucket 使用 `rate(...[$__rate_interval])` 后计算 `histogram_quantile()` | 时间，`$__rate_interval` | 保留 `le`，只聚合同粒度数据 |
| 延迟样本数 | 必选 | P95 是否有足够样本 | `increase(<histogram>_count[$__rate_interval])` | 个数，同窗 | 与 P95 使用相同 selector 和时间窗口；固定窗口时使用相同固定 range |
| CPU 边界摘要 | 必选 | CPU 是否接近已配置边界 | usage 与 request/limit 对照 | cores、百分比 | 没有边界时展示绝对值，不伪造百分比 |
| 内存边界摘要 | 必选 | 内存是否接近已配置边界 | working set 与 request/limit 对照 | bytes、百分比 | 同时提供绝对值和比例 |

如果服务没有业务任务，使用 HTTP 请求作为 SLI 对象。如果它是异步任务服务，
业务吞吐和任务成功率优先于高频轮询接口数量。

## 业务负载与系统容量

这一层解释“负载是什么、处理能力是否饱和、运行边界在哪里”。一个 Panel 可以用
多条 series 对照 usage、requests 和 limits，不必为每个数值单独建图。

| Panel | 必选性 | 回答的问题 | 查询模式 | 关键约束 |
| --- | --- | --- | --- | --- |
| 吞吐和结果趋势 | 必选 | 负载变化时成功、失败和完成速率如何变化 | 结果 Counter 的 `rate()` | 状态分类互斥；保留业务需要的维度 |
| in-flight | 有并发任务时 | 当前有多少任务正在处理 | Gauge 直接值 | 不使用 `rate()` |
| 队列长度 | 有任务队列时 | 待处理任务是否持续增加 | Gauge 直接值 | 多队列时保留受控队列名称 |
| 队列等待时间 | 能采集等待时间时 | 任务在执行前等待多久 | Gauge 或等待时间 Histogram | 与处理耗时分开展示；配样本数 |
| 单位业务容量增量 | 业务会产生持久数据时 | 每个成功请求或任务带来多少存储净增长 | 存储 Gauge 首尾净变化 / 成功 Counter 增量 | 处理零分母；写清是净变化还是新增总量，共享存储无法归因时明确说明 |
| CPU usage / request / limit | 必选 | 使用量和调度边界如何变化 | cores 趋势和比例 | 聚合范围与目标 workload 一致 |
| CPU throttling | 配置 CPU limit 时 | CPU 是否因限额被节流 | 同窗口 `rate()` 或 `increase()` 的 throttled / periods | 两边使用相同窗口；没有 limit 时标记不适用 |
| 内存 working set / request / limit | 必选 | 内存是否接近 OOM 边界 | bytes 趋势和比例 | 不只展示比例 |
| 副本状态 | 必选 | 期望副本是否全部可用 | desired、ready、available 对照 | 不使用 `max(ready)` 代替副本统计 |
| restart / OOM | 必选 | 是否发生 restart，以及是否有 OOM 证据 | restart 使用 `increase(...restarts_total[$__range])`；OOM 优先使用带时间语义的事件指标 | `last_terminated_reason` 只表示最近一次终止原因，不能证明 OOM 发生在当前窗口；没有事件指标时必须写清这一限制 |

节点和集群层面的资源细节优先链接
[Kubernetes Mixin](https://github.com/kubernetes-monitoring/kubernetes-mixin) Dashboard，
服务模板不重复复制整个集群监控页面。

## 依赖与故障定位

依赖默认统一汇总，只有关键依赖具有特殊容量边界或独立 SLO 时才增加专项 Panel。

| Panel | 必选性 | 回答的问题 | 查询模式 | 关键约束 |
| --- | --- | --- | --- | --- |
| 依赖调用量 | 有外部依赖时 | 哪个依赖的调用量发生变化 | 依赖 Counter 按低基数名称聚合 | 不按完整 URL 或实例无限展开 |
| 依赖调用成功率 | 有外部依赖时 | 本服务观察到的依赖调用是否失败 | client-observed `good / valid` | 不能宣称是依赖服务整体可用性 |
| 依赖 P95 | 有外部依赖时 | 慢调用集中在哪个依赖 | 对 Histogram bucket 使用 `rate(...[$__rate_interval])` 后计算 P95 | 配同窗口样本数 |
| 依赖样本数 | 有外部依赖时 | 分位数是否可信 | `increase(<histogram>_count[$__rate_interval])` | 与 P95 同 selector、同窗口；固定窗口时使用相同固定 range |
| 业务阶段 P95 | 有多阶段任务时 | 任务时间主要花在哪一阶段 | 按受控 stage 聚合 `rate(..._bucket[$__rate_interval])` 后计算 P95 | 文档级、页面级等粒度分开 |
| 业务阶段样本数 | 有多阶段任务时 | 各阶段是否有足够样本 | 按 stage 统计 `increase(..._count[$__rate_interval])` | 样本数差异大时不能直接排序解释 |
| 专项容量信号 | 关键依赖需要时 | 存储、连接池或缓存是否接近边界 | 依赖提供的 Gauge/Counter | 指标类型和容量语义必须先核对 |
| 故障下钻 | 条件启用 | 下一步去哪里找单次问题 | Dashboard/data link | 保留变量和时间；Logs/Traces 未接入时明确标记 |

## 查询和展示规则

### 数据状态

| 状态 | 展示 | 禁止做法 |
| --- | --- | --- |
| `0` | 正常数值 | 把无 series 强制补成 0 |
| `No data` | 灰色，说明没有 series 或样本不足 | 映射成 100% 可用 |
| `Target down` | 红色，指向采集目标 | 只显示业务指标为 0 |
| `Query error` | 保留错误信息 | 回退到旧值或固定值 |

`or vector(0)` 只有在指标存在性已经单独验证、且零值语义明确时才使用。

### 时间窗口

- `rate()` 默认使用 `$__rate_interval`。
- 整个 Dashboard 时间范围的累计数使用 `$__range`。
- 固定窗口写入标题或 description，避免和 Dashboard time picker 混淆。
- 性能测试使用固定开始和结束时间，测试结束后关闭自动刷新。

### 分位数

- 默认展示 P95 和同窗口样本数。
- P99 只在样本量足够且确实需要长尾分析时增加。
- P90、P95、P99 需要同时观察时放在一张趋势图中，不复制三张 Panel。
- 指标名称、代码 observe 的值、Histogram buckets 和 Grafana unit 必须同单位。

### 阈值和颜色

阈值只能来自 SLO、资源配置、容量测试结论或团队运行策略。没有来源时使用中性色。

| 颜色 | 含义 |
| --- | --- |
| 绿色 | 达到已确认目标 |
| 黄色 | 接近已确认边界 |
| 红色 | 已经违反目标或目标状态为 false |
| 灰色 | 未知、无数据或不适用 |

成功任务数、吞吐量等“越大不一定越坏”的指标不能简单设置上限红色阈值。

## Dashboard as Code

- Dashboard JSON 是仓库中的 source of truth。
- Grafana UI 用于试验；正式改动需要导出、review 并回写仓库。
- 优先使用 provisioning 或受控导入脚本部署。
- Dashboard 记录稳定 UID、owner、适用服务、Grafana 版本和最近复核时间。
- Library Panel 可以复用通用 Panel，但 Library Panel 定义也要版本化，并和引用方一起验证。
- 当前阶段优先使用原生 JSON，不为简单 Dashboard 提前引入复杂生成工具。

## 最小验收标准

- [ ] 三个逻辑层都已覆盖；不适用的条件模块写明原因。
- [ ] 单 Row 不超过 8 个 Panel，单 Dashboard 不超过 24 个 Panel。
- [ ] 变量命名和级联范围统一，Panel 只应用其粒度需要的变量；不存在硬编码数据源 UID。
- [ ] 成功 SLI 写清分子、分母、窗口和样本数；SLO 有真实来源或明确标记为待定义。
- [ ] P95 与样本数使用相同 selector、粒度和时间窗口。
- [ ] Counter、Gauge、Histogram 使用符合类型的 PromQL。
- [ ] 单位与代码记录值、metric 名称和 buckets 一致。
- [ ] Panel 写清统计和归因边界，共享资源或客户端视角不会被外推成整体结论。
- [ ] 已分别验证 `0`、`No data`、`Target down` 和 `Query error`。
- [ ] CPU、内存同时提供绝对值、配置边界和饱和信号。
- [ ] 阈值有可追溯来源，未知状态显示为灰色。
- [ ] Dashboard JSON 可以从仓库重新导入或 provision。
- [ ] Dashboard link 保留变量和时间范围。

## 参考资料

- [Grafana dashboard best practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Grafana variables](https://grafana.com/docs/grafana/latest/dashboards/variables/add-template-variables/)
- [Prometheus Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus Monitoring Mixins](https://monitoring.mixins.dev/)
- [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus)
