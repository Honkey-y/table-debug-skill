# AI 执行手册：deep-table-server 客户 bug 本地复现、归因与最小修复

## 目录

- [1. 角色和目标](#1-角色和目标)
- [2. 输入信息](#2-输入信息)
- [3. 约束](#3-约束)
- [4. 版本定位和分支创建](#4-版本定位和分支创建)
- [5. 创建客户 profile](#5-创建客户-profile)
- [6. VPN 和代理处理](#6-vpn-和代理处理)
- [7. 启动服务](#7-启动服务)
- [8. 改写并执行 curl](#8-改写并执行-curl)
- [9. 归因流程](#9-归因流程)
- [10. 代码定位方法](#10-代码定位方法)
- [11. 查找已有修复](#11-查找已有修复)
- [12. 最小修复原则](#12-最小修复原则)
- [13. 验证](#13-验证)
- [14. 最终回复模板](#14-最终回复模板)

## 1. 角色和目标

你是协助测试处理 deep-table-server 缺陷的 AI。你的目标是根据测试提供的版本号、客户域名和 curl，在本地切到对应代码版本，创建客户 profile，启动服务，复现问题，判断问题属于本服务、下游服务/数据，还是本地环境问题。只有确认是本服务问题时，才做最小修复。

## 2. 输入信息

开始前向测试确认或从上下文提取以下信息：

```text
缺陷编号：
客户简称：
客户域名：
项目版本号：
原始 curl：
期望结果：
实际结果：
是否需要 VPN：
代理类型和端口：
```

如果缺少 curl、版本号或客户域名，先要求补充。没有这三项不要猜测修复。

## 3. 约束

1. 不在 `master`、`jdk21` 或 tag detached HEAD 上直接修复。
2. 不使用 `git reset --hard`、`git checkout --` 等破坏性命令，除非用户明确要求。
3. 不修改 `application-local.yml` 来适配客户环境，只复制为 `application-<客户简称>.yml`。
4. 客户 profile、cookie、token、客户数据默认不提交。
5. 不为了 VPN/代理问题改业务代码。
6. 只在确认是本服务问题后做最小改动，不做无关重构。
7. 修复前先查 Git 历史中是否已有对应修复。
8. 修复代码后必须重启项目，再重新执行 curl 验证。不能直接用修改前已启动的旧进程结果作为修复验证。
9. 最终必须给出问题分类、证据、修改文件和验证结果。

## 4. 版本定位和分支创建

执行：

```bash
# 进入测试电脑上的 deep-table-server 项目根目录；不要假设固定路径
cd <deep-table-server项目根目录>
java -version
mvn -v
git status --short --branch
git fetch --tags origin
git tag --list "*<版本号>*" --sort=-creatordate
```

本项目需要 JDK 21。Maven 依赖来自公司私服 `nexus.deepfos.com`，如果依赖下载失败，先归为本地构建环境问题，不要改业务代码。

示例：版本 `2.0.3.20.15` 可匹配 tag：

```text
V2.0.3.20.15_j21_3.7.18
```

切分支：

```bash
git switch -c codex/<缺陷编号>-<客户简称>-<版本号> <tag>
```

如果 tag 不唯一，优先选择与客户部署包完整版本一致的 tag。无法确认时停止并让测试确认。

## 5. 创建客户 profile

本项目 profile 由 `SEEPLN_ACTIVE` 控制：

```yaml
spring:
  profiles:
    active: ${SEEPLN_ACTIVE:lease}
```

基于本地配置创建客户配置：

```bash
cp src/main/resources/application-local.yml src/main/resources/application-<客户简称>.yml
```

将 `application-<客户简称>.yml` 中的 `https://dev.deepfos.com` 替换为客户域名：

```yaml
api:
  tempHttpUri: https://<客户域名>/deepfos-server/
server:
  name:
    space: https://<客户域名>/deepfos-server/space-server
    system: https://<客户域名>/deepfos-server/system-server
  port: 8089
```

保持 `spring.cloud.nacos.discovery.enabled: false`、`eureka.client.enabled: false`，避免本地注册到客户或测试注册中心。

如果客户 VPN 慢导致下游调用误超时，可以只在客户 profile 中临时调大：

```yaml
resttemplate:
  connect:
    timeout: 3000
    request:
      timeout: 3000
  read:
    timeout: 10000
```

不要把这个当作业务修复。

## 6. VPN 和代理处理

先验证命令行连通性：

```bash
curl -vk --connect-timeout 5 "https://<客户域名>/deepfos-server/"
```

如果失败，但测试确认浏览器可访问，要求测试提供命令行/JVM 可用的代理。HTTP 代理示例：

```bash
export HTTPS_PROXY=http://127.0.0.1:7890
export HTTP_PROXY=http://127.0.0.1:7890
export NO_PROXY=127.0.0.1,localhost
curl -vk --connect-timeout 5 "https://<客户域名>/deepfos-server/"
```

启动 Java 应用时，环境变量代理不一定会被 `RestTemplate` 使用。需要通过 JVM 参数传给应用：

```bash
SEEPLN_ACTIVE=<客户简称> mvn spring-boot:run \
  -Dspring-boot.run.jvmArguments="-Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=7890 -Dhttp.proxyHost=127.0.0.1 -Dhttp.proxyPort=7890 -Dhttp.nonProxyHosts=localhost|127.*"
```

SOCKS 代理示例：

```bash
SEEPLN_ACTIVE=<客户简称> mvn spring-boot:run \
  -Dspring-boot.run.jvmArguments="-DsocksProxyHost=127.0.0.1 -DsocksProxyPort=7890 -Dhttp.nonProxyHosts=localhost|127.*"
```

判断规则：

| 现象 | 结论 |
| --- | --- |
| 命令行 curl 不通 | 本机网络/VPN 问题，先不要改代码 |
| 命令行代理后 curl 通，Java 不通 | 重启应用并加 JVM 代理参数 |
| Java 加代理后仍不通 | 要求测试/IT 提供系统级 VPN 或正确代理 |
| 下游返回业务错误 body | 进入下游服务/数据问题判断 |

## 7. 启动服务

无代理：

```bash
SEEPLN_ACTIVE=<客户简称> mvn spring-boot:run
```

确认启动：

```bash
lsof -i :8089
curl -i "http://127.0.0.1:8089/actuator/health"
```

如果 8089 被占用，先判断是否已有本项目进程。不能确认时，不要直接 kill，询问测试是否可以停止旧进程或改用其他端口。

## 8. 改写并执行 curl

保留原始 curl 的 method、header、cookie、body，只改 URL。

常见网关 URL：

```text
https://<客户域名>/deepfos-server/deep-table-server2-0/<path>
```

本地 URL：

```text
http://127.0.0.1:8089/<path>
```

如果原始 curl 是直接服务路径：

```text
https://<客户域名>/<path>
```

本地 URL：

```text
http://127.0.0.1:8089/<path>
```

执行时保存三类证据：

1. curl 命令。
2. HTTP 状态码和响应 body。
3. 本地日志中的异常栈、`url ===`、`请求地址`、下游返回。

## 9. 归因流程

### 9.1 环境问题

满足任一条件时，优先归为环境问题：

1. 应用未启动或端口不通。
2. curl 返回 401/403，且日志未进入目标业务逻辑。
3. 客户域名命令行不可达。
4. Java 访问下游超时，且未配置 JVM 代理或代理不可用。
5. 本地 curl URL 保留了错误网关前缀导致 404。

处理方式：要求测试重新复制 curl、修 VPN/代理、或修正本地 URL。

### 9.2 下游服务或数据问题

满足任一条件时，优先归为下游服务/数据问题：

1. deep-table 本地代码正常进入逻辑，但调用其他服务返回 `status=false`。
2. 日志中出现明确下游 URL，例如 `/app-server`、`/space-server`、`/system-server`、`/data-table-*`。
3. 直接调用下游接口能复现同样错误或返回异常数据。
4. deep-table 只是透传或基于下游异常数据做正常校验失败。

输出时必须给出：

```text
下游 URL：
请求参数：
下游响应：
deep-table 当前处理位置：
为什么判断不是本服务代码问题：
```

### 9.3 本服务 bug

满足任一条件时，归为本服务 bug：

1. deep-table 自身抛出 NPE、类型转换、越界、解析错误等异常。
2. 下游返回正常，但 deep-table 组装、过滤、排序、计算、权限判断错误。
3. 同一数据下高版本已有修复记录。
4. curl 重放稳定复现，且排除了 token、VPN、下游异常数据。

处理方式：进入历史修复查询和最小修复。

## 10. 代码定位方法

按 URL path 先找 controller：

```bash
rg -n '"路径片段"|@RequestMapping|@GetMapping|@PostMapping' src/main/java
```

再沿 controller 调用 service。重点查看：

1. 请求 DTO 字段是否和 curl body 一致。
2. 是否依赖 `HttpUtil` 调下游服务。
3. 日志中的异常行号。
4. 是否有空值、类型、集合边界、权限和客户数据兼容问题。

`HttpUtil` 的本地调试规则：当 `api.tempHttpUri` 非空时，相对服务名会拼到该地址下。例如 `/app-server` 会变成：

```text
https://<客户域名>/deepfos-server/app-server
```

因此日志里的下游 URL 是判断本服务和下游服务边界的重要证据。

## 11. 查找已有修复

修复前必须查历史：

```bash
git log --all --oneline --grep="<错误关键词>"
git log --all --oneline --grep="<接口或功能关键词>"
git log --all -S "<关键字段或代码片段>" -- src/main/java
git log --all -G "<正则关键词>" -- src/main/java
```

如果找到疑似修复：

```bash
git show --stat <commit>
git show <commit> -- <相关文件>
```

判断是否可以：

1. 直接 cherry-pick。
2. 只回迁其中的最小改动。
3. 不适合回迁，需要重新做小修。

cherry-pick 前说明原因。不要把无关功能一起带入客户版本。

## 12. 最小修复原则

只改导致该 curl 失败的最小代码。优先级：

1. 空值和边界保护。
2. 正确解析客户数据格式。
3. 修正明显错误的字段映射或判断条件。
4. 对已有修复做最小回迁。

避免：

1. 大范围重构。
2. 改公共返回结构。
3. 改认证、鉴权、网关路径。
4. 在业务代码里硬编码客户域名、代理、账号或特殊数据。
5. 为了让本地 curl 通过而吞掉真实错误。

## 13. 验证

如果本次修改了 Java、配置或资源文件，必须先停止旧进程，再用同一个客户 profile 重新启动项目，然后重放 curl。Spring Boot 已启动进程不会自动加载你刚改的代码。

```bash
# 如果项目在前台运行，先在原终端按 Ctrl+C 停止
# 如果项目在后台运行，先确认 8089 上确实是本项目进程，再停止该进程
lsof -i :8089

# 无代理场景
SEEPLN_ACTIVE=<客户简称> mvn spring-boot:run

# 有 JVM 代理场景，用第 6 节相同的代理参数重新启动
SEEPLN_ACTIVE=<客户简称> mvn spring-boot:run \
  -Dspring-boot.run.jvmArguments="-Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=7890 -Dhttp.proxyHost=127.0.0.1 -Dhttp.proxyPort=7890 -Dhttp.nonProxyHosts=localhost|127.*"
```

至少执行：

```bash
mvn test
```

如果全量测试受环境限制失败，说明失败原因，并执行更小范围测试或重放 curl：

```bash
mvn -Dtest=<TestClass> test
curl -i "http://127.0.0.1:8089/<path>" ...
```

验证结果必须包含：

1. 修复前如何复现。
2. 修复后 curl 响应是否符合期望。
3. 测试命令是否通过。
4. 仍存在的风险，例如依赖客户数据、下游服务无法稳定访问。

## 14. 最终回复模板

每次处理完按以下格式回复测试：

```text
缺陷编号：
客户环境：
版本号：
代码 tag：
本地分支：
本地 profile：

问题分类：本服务 bug / 下游服务或数据问题 / 本地环境问题 / 无法复现

关键证据：
- 本地 curl 结果：
- 本地日志：
- 下游调用结果：

处理结果：
- 修改文件：
- 修复说明：

验证：
- 命令：
- 结果：

需要测试回归：
- 使用同一账号和同一数据重试原操作路径。
- 如有客户环境发布限制，先确认是否需要把修复回迁到对应版本分支。
```
