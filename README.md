# ShallowEnd-Labs

ShallowEnd 测试环境集合，按 **CVE（真实漏洞）** 组织，每个靶场对应一个可复现漏洞的
Node.js 环境，用于验证注入与连接。靶场优先使用**真实开源项目 + 钉住的漏洞版本**
（`kind: upstream`），真实目标不可得时使用自写载体（`kind: carrier`，README 标注理由）。

> ⚠️ **免责声明**：本仓库所有环境均为**故意保留漏洞**的本地测试靶场，仅限在
> 本地授权环境下进行安全研究与测试，严禁用于任何未授权目标。

## 目录结构

| 目录 | 说明 |
|------|------|
| `base/` | 靶场环境（按 CVE-ID 命名，一目录一 CVE） |
| `database/` | 数据库功能测试常驻栈：MySQL/PostgreSQL/SQLite 容器与初始化/seed 脚本，独立 compose（`docker compose -f database/docker-compose.yml up -d` 启动），供数据库连接/驱动功能测试用 |
| `injectors/` | 按 CVE 命名的内存马注入器（靶场唯一注入真源） |
| `loadbalance/` | 预留拓扑骨架（规划中，暂无实现） |
| `network/` | 预留拓扑骨架（规划中，暂无实现） |
| `shlabs.sh` | 统一生命周期管理脚本（自动发现 `base/*/shlabs.yml`） |
| `TESTING.md` | **测试指引**：逐环境讲解靶场信息与注入方法（后续测试从这里开始） |
| `AGENTS.md` | 仓库约定（新增/修改环境必读） |
| `THIRD_PARTY.md` | 上游项目归属（repo / ref / license / 实验室改动） |

## 环境清单

| 环境 | CVE | 漏洞 | 目标 | 端口 |
|------|-----|------|------|------|
| `base/CVE-2025-55182` | CVE-2025-55182 | React 19 RSC Flight 反序列化 RCE（CVSS 10.0） | RealWorld Conduit（cjfff/realworld-nextjs16 + gothinkster API） | 21501（API 21511） |
| `base/CVE-2026-73649` | CVE-2026-73649 | velocityjs ≤2.1.6 SSTI → RCE（CVSS 9.8） | VeloForge（carrier） | 21503 |
| `base/CVE-2026-45618` | CVE-2026-45618 | liquidjs <10.26.0 SSTI → RCE（CVSS 10.0，无补丁） | dungeon-revealer | 21504 |
| `base/CVE-2026-77413` | CVE-2026-77413/77414/77415 | jsonata <1.8.8/2.0.0–2.2.0 lookup 原型链逃逸 → RCE（CVSS v4 9.3 ×3，三 CVE 共池） | Node-RED 4.1.11（官方镜像，默认无认证，**无 patch**） | 21505 |
| `base/CVE-2026-73649-pm2` | CVE-2026-73649 | 同 73649（velocityjs ≤2.1.6 SSTI → RCE） | VeloForge（carrier）**pm2 cluster 3 worker 拓扑变体**（实例探测多实例验收） | 21506 |
| `base/CVE-2026-73649-node-cluster` | CVE-2026-73649 | 同 73649（velocityjs ≤2.1.6 SSTI → RCE） | VeloForge（carrier）**纯 Node cluster 3 worker 拓扑变体**（无 pm2 IPC 边界路径） | 21507 |
| `base/CVE-2026-42922` | CVE-2026-42922 | FUXA ≤1.3.2 `/nodered` 授权绕过 → 内嵌 Node-RED 部署恶意 flow → RCE（CVSS 9.8，TALOS-2026-2419；内嵌 jsonata 2.0.6 同场双洞） | FUXA 1.3.2（官方镜像，secure 主靶 + legacy-open 变体，**无 patch**） | 21508 |
| `base/CVE-2026-86076` | CVE-2026-86076 | n8n 表达式沙箱逃逸：类字段 `__sanitize` 重绑定动态作用域 sanitizer → 宿主 `Function` 构造器 → 主进程任意 JS（CVSS v3.1 8.8，GHSA-hw8v-xxg5-vvvx） | n8n 1.122.4（官方镜像，1.x 存量线，无 vm 表达式引擎，**无 patch**） | 21509 |

> 拓扑变体环境复用主环境的载体/钉版/注入器（单一真源），仅部署形态不同，
> 约定见 `AGENTS.md`「拓扑变体环境」。

## 生命周期

```
clean(清理) → up(启动) → inject(注入) → down(关闭)
```

| 命令 | 说明 |
|------|------|
| `./shlabs.sh list` | 列出所有可用环境（自动发现） |
| `./shlabs.sh clean <env>` | 清理：停止并删除容器/网络/卷/镜像 |
| `./shlabs.sh up <env>` | 启动：构建镜像 + 启动容器 |
| `./shlabs.sh inject <env> --loader <壳文件>` | 注入用户自备的 emit 壳（前置漏洞版本校验门；**铁律：唯一参数，无 --key、无内置模板**） |
| `./shlabs.sh test <env>` | 全生命周期自测：clean → up → 健康检查 → inject → down |
| `./shlabs.sh down <env>` | 关闭：停止并删除容器 |
| `./shlabs.sh reset <env>` | 重置：clean + up |
| `./shlabs.sh logs <env>` | 查看日志 |
| `./shlabs.sh info <env>` | 查看环境信息 |

注入载荷一律用户自备（`--loader`，`shallowend_payload_generate` 产物）；线协议常量
（`next-action` = SHA1(key)、RC4 = MD5(key)[:16]）烘在壳内，由生成时所选 profile 决定。

## 快速开始

```bash
# 启动 velocityjs 靶场
./shlabs.sh up CVE-2026-73649

# 注入内存马（连通性验证用 ShallowEnd 实连 webshell_test）
# 先在 ShallowEnd 生成 emit 壳（shallowend_payload_generate / 生成页），然后：
./shlabs.sh inject CVE-2026-73649 --loader ~/Library/Caches/ShallowEnd/generated/<壳文件>.js

# 清理
./shlabs.sh clean CVE-2026-73649
```

逐环境的目标拓扑、触发端点、预期输出与常见问题见 **[TESTING.md](./TESTING.md)**。

## 许可

本仓库代码 MIT（[LICENSE](./LICENSE)）；构建期引入的上游项目归属见
[THIRD_PARTY.md](./THIRD_PARTY.md)。
