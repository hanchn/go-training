## 0. 课程目标与学习路径

* 目标：能独立写服务、写并发、写 CLI、做工程化、能排障与性能优化
* 路线建议

  * **入门（语法+工具链）→ 标准库实战 → 并发模型 → Web 服务 → 工程化 → 性能与生产**
* 开发环境统一：Go 版本策略、IDE、代码规范、目录结构

---

## 1. Go 基础与工具链（最短上手）

1. [Go 安装与版本管理（gvm/asdf/官方安装）](./docs/01/01.md)
2. [`go env / go version / go help`](./docs/01/02.md)
3. [Go Modules：`go mod init/tidy/vendor`](./docs/01/03.md)
4. [常用命令：`go run/build/test/fmt/vet/doc/list`](./docs/01/04.md)  
5. [代码风格：`gofmt`、`goimports`、`golangci-lint`（规则选择）](./docs/01/05.md) 
6. [Debug：Delve（断点、变量、goroutine 视图）](./docs/01/06.md)

练习：

* 写第一个 CLI（参数、输出、错误码）
* 用 `go test` 跑起单元测试

---

## 2. 语言核心语法（掌握“写得对”）

1. [基本类型与零值：int/float/string/bool/rune](./docs/02/01.md)
2. [变量、常量、iota](./docs/02/02.md)
3. [控制流：if/switch/for（Go 的 for 变体）](./docs/02/03.md)
4. [函数：多返回值、命名返回、defer、匿名函数、闭包](./docs/02/04.md)
5. [指针与值语义：拷贝成本、逃逸直觉](./docs/02/05.md)
6. [复合类型：array/slice/map](./docs/02/06.md)

   * slice 扩容机制、append 语义、copy
   * map 的读写、遍历、并发不安全
7. 字符串与编码：UTF-8、rune、bytes/buffer

练习：

* 实现一个小型数据处理工具：读取文件→解析→聚合→输出

---

## 3. 结构体、方法、接口（Go 的“设计哲学”）

1. [struct 设计：字段可见性、标签 tag（json/yaml）](./docs/03/01.md)
2. [方法与 receiver：值接收者 vs 指针接收者](./docs/03/02.md)
3. [接口：隐式实现、接口组合、空接口与泛型取代思路](./docs/03/03.md)
4. [错误处理：`error`、wrap、`errors.Is/As`](./docs/03/04.md)
5. [依赖注入的朴素方式：interface + 构造函数（不用框架也能做）](./docs/03/05.md)

练习：

* 设计一个可扩展的“策略模式”：不同规则计算不同折扣/运费

---

## 4. 标准库实战（生产力来源）

1. [I/O：os/io/bufio，文件、目录、权限](./docs/04/01.md)
2. [编解码：encoding/json、csv、yaml（第三方）](./docs/04/02.md)
3. [时间：time、timer/ticker](./docs/04/03.md)
4. [正则与字符串：regexp/strings](./docs/04/04.md)
5. [网络：net/http 基础、client/server、超时与重试](./docs/04/05.md)
6. [上下文：context（取消、超时、链路传递）](./docs/04/06.md)

练习：

* 写一个“HTTP 抓取 + 解析 + 落盘”的小工具（并发抓取版留到后面）

---

## 5. 并发与同步（Go 的核心竞争力）

1. [goroutine：调度模型直觉、常见坑（泄漏、无限阻塞）](./docs/05/01.md)
2. [channel：无缓冲/有缓冲、关闭语义、方向、select](./docs/05/02.md)
3. [sync：Mutex/RWMutex/Once/WaitGroup/Cond/Pool](./docs/05/03.md)
4. [原子操作与竞态：atomic、`-race`](./docs/05/04.md)
5. [并发模式（强烈建议讲透）](./docs/05/05.md)

   * worker pool
   * fan-in/fan-out
   * pipeline
   * bounded concurrency（限流）
   * context 驱动取消
6. 并发安全设计：map 并发、不可变对象、copy-on-write

练习：

* 实现一个限流并发抓取器：最大并发 N、超时取消、结果聚合、失败重试

---

## 6. Web 服务开发（能落地做业务）

1. [net/http：路由、handler、中间件写法](./docs/06/01.md)
2. [参数处理：path/query/body、校验](./docs/06/02.md)
3. [响应规范：错误码、错误结构、traceId](./docs/06/03.md)
4. [日志：结构化日志（zap/zerolog），请求日志与采样](./docs/06/04.md)
5. [配置管理：env + config file（viper/koanf）](./docs/06/05.md)
6. [Graceful shutdown：优雅退出、连接关闭](./docs/06/06.md)
7. [常见 Web 组件](./docs/06/07.md)

   * 鉴权：JWT/Session
   * CORS
   * 限流：token bucket/leaky bucket（实现或用库）
   * 统一超时：server/client timeout
8. 框架选型：Gin/Fiber/Echo（为什么很多场景 `net/http` 也够）

练习：

* 写一个带中间件的 REST API：CRUD + 统一错误处理 + 优雅退出

---

## 7. 数据库与缓存（业务系统必修）

1. [SQL 基础：database/sql、连接池、事务](./docs/07/01.md)
2. [ORM vs SQL：GORM / sqlx（取舍与规范）](./docs/07/02.md)
3. [常见坑：N+1、慢查询、超时、连接泄漏](./docs/07/03.md)
4. [Redis：缓存策略（旁路缓存/写穿/写回）、一致性与雪崩](./docs/07/04.md)
5. [消息队列入门：异步任务、幂等、重试（概念与实践）](./docs/07/05.md)

练习：

* 实现“订单/库存”简化服务：事务、幂等 key、重试与补偿

---

## 8. 工程化与项目结构（团队可维护）

1. [项目布局：cmd/internal/pkg（为什么这么分）](./docs/08/01.md)
2. [分层：handler/service/repo（或 hexagonal/clean）](./docs/08/02.md)
3. [测试体系：](./docs/08/03.md)

   * 单测：table-driven tests
   * mock：接口 mock、httptest
   * 集成测试：testcontainers（可选）
4. [Makefile/Taskfile、CI（lint/test/build）](./docs/08/04.md)
5. [版本与发布：semantic version、构建产物、docker](./docs/08/05.md)
6. [代码质量：lint 规则集、review checklist](./docs/08/06.md)

练习：

* 把前面 Web 项目工程化：目录重构 + CI + docker 化

---

## 9. 性能优化与排障（上线后的必备技能）

1. [Profiling：pprof（CPU/内存/阻塞/互斥）](./docs/09/01.md)
2. [内存与 GC：常见导致 GC 压力的写法](./docs/09/02.md)
3. [逃逸分析：`-gcflags=-m` 看懂提示](./docs/09/03.md)
4. [性能基准：benchmark、对比优化](./docs/09/04.md)
5. [线上排障套路：](./docs/09/05.md)

   * QPS/延迟/错误率
   * goroutine 泄漏排查
   * 连接池耗尽
   * 超时雪崩与重试风暴
6. [可观测性：metrics（prometheus）、tracing（OpenTelemetry）](./docs/09/06.md)

练习：

* 给服务加 metrics + pprof，并完成一次“定位延迟飙升”的演练

---

## 10. 进阶主题（按方向选学）

1. [泛型（Go1.18+）：约束、泛型数据结构、注意点](./docs/10/01.md)
2. [反射与代码生成：reflect、go:generate](./docs/10/02.md)
3. [unsafe（了解边界，谨慎使用）](./docs/10/03.md)
4. [gRPC：proto、拦截器、超时、重试](./docs/10/04.md)
5. [微服务治理：熔断、限流、降级、服务发现（概念+落地）](./docs/10/05.md)
6. [云原生：Docker/K8s、readiness/liveness、优雅发布](./docs/10/06.md)

---

## 11. 综合项目（建议作为结课）

给一个“能对外演示”的项目：

* **电商/内容类 API 网关 + 商品服务**（REST/gRPC 均可）
* 具备：

  * 登录鉴权
  * 数据库 + Redis 缓存
  * 并发 worker 处理异步任务
  * metrics + tracing + pprof
  * CI + Docker
  * 压测脚本 + 性能报告

---

