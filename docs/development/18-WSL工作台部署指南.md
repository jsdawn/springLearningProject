# 18 - WSL 工作台部署指南（部署工作台 + 本地 WSL 全链路）

本文记录用**部署工作台（deploy-workbench）**把本项目的四个服务持续部署到本机 WSL2 Ubuntu 的完整方案与实测步骤，包含中间件编排、工作台流水线配置、业务编排、首次发布、种子数据导入、接口验证和踩坑记录。

适用场景：Windows 本机学习/联调环境，WSL2 内跑 Docker，无公网入站。与 [17-自动部署流水线集成说明](17-自动部署流水线集成说明.md) 的「GitHub 托管 runner + SSH 到 Lighthouse」方案互斥，二选一即可。

---

## 一、环境与目录规划

### 1.1 前置条件

- Windows 开启 WSL2，发行版 Ubuntu，已启用 systemd。
- WSL 内安装 Docker Engine 与 `docker compose`（v2），当前用户 `jsdawn` 在 `docker` 组。
- 工作台部署在 WSL 内（容器 `deploy-workbench-wsl`，浏览器访问 `http://localhost:8766`），WSL 需开启 SSH（2222 端口）供工作台连接执行命令。
- WSL 可直连 GitHub（拉代码、拉镜像）。

### 1.2 目录约定

| 目录 | 用途 | 所有者 |
|---|---|---|
| `/opt/infra/spring-learning/` | 中间件编排 `.env` 与 Seata 配置 | `jsdawn:jsdawn` |
| `/opt/apps/spring-learning-api/` | 业务部署目录：`docker-compose.yml`、`deploy.env`、`current` 软链、`releases/`、`_workspace/` | `jsdawn:jsdawn` |

`/opt/infra` 需先由 root 创建并改属主（不要 `chmod 777 /opt`）：

```bash
sudo mkdir -p /opt/infra/spring-learning
sudo chown -R jsdawn:jsdawn /opt/infra
```

> 部署目录 `/opt/apps/spring-learning-api` 由工作台首次发布时自动创建；`deploy.env` 需首次手工放入。

### 1.3 端口规划

| 组件 | 容器端口 | 宿主端口（均绑 127.0.0.1） |
|---|---|---|
| MySQL 8.0 | 3306 | 23306 |
| Nacos 2.5.3 | 8848 | 28848 |
| Redis 5.0.14 | 6379 | 26379 |
| RabbitMQ 3.12 | 5672 / 15672 | 25672 / 25673 |
| Seata 1.6.1 | 8091 / 7091 | 28091 / 27091 |
| gateway-service | 8080 | 28080 |
| user-service | 8081 | 28081 |
| product-service | 8082 | 28082 |
| order-service | 8083 | 28083 |

- 中间件宿主映射仅供本机调试（如 Navicat 连 23306、看 RabbitMQ 管理台 25673），业务容器之间一律走 Docker 网络内的容器名与容器端口。
- 业务端口避开 WSL 上其他项目（如 store-ops 占用的 18080/8080 等）。

### 1.4 网络与 Compose 项目名约定（重要）

- 共享网络：`spring-learning`（infra 编排创建，业务编排 `external: true` 引用）。
- Compose 项目名必须彼此不同：
  - 中间件：`name: spring-learning`
  - 业务：`name: spring-learning-api`（= 部署目录名）
- 否则两边会被识别成同一个 Compose 项目：容器混在一起，业务全量发布 `up -d --force-recreate --remove-orphans` 会把 mysql/nacos 等中间件当孤儿容器删掉，任一目录 `docker compose down` 也会连带停掉另一边。

---

## 二、中间件编排（一次性）

### 2.1 `/opt/infra/spring-learning/docker-compose.yml`

```yaml
name: spring-learning

# 路径：/opt/infra/spring-learning/
# 依赖文件：
#   .env                          MYSQL_ROOT_PASSWORD / RABBITMQ_USERNAME / RABBITMQ_PASSWORD
#   seata/config/application.yml  从仓库 deploy/seata/config/application.yml 复制
# 启动：docker compose up -d
services:
  mysql:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?}
      MYSQL_DATABASE: mall_db
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    ports:
      # 业务容器走 spring-learning 内的 mysql:3306，宿主映射只为本机调试，绑 127.0.0.1 不对外暴露
      - "127.0.0.1:23306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    mem_limit: 512m
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 12
    networks: [spring-learning]

  nacos:
    image: nacos/nacos-server:v2.5.3
    restart: unless-stopped
    environment:
      MODE: standalone
      TZ: Asia/Shanghai
      JVM_XMS: 256m
      JVM_XMX: 384m
    ports:
      - "127.0.0.1:28848:8848"
    volumes:
      # 内嵌 derby 配置存这里；不挂卷的话容器重建后已发布的 Nacos 配置会丢
      - nacos_data:/home/nacos/data
      - nacos_logs:/home/nacos/logs
    mem_limit: 512m
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8848/nacos/v1/console/health/readiness || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 30
      start_period: 30s
    networks: [spring-learning]

  redis:
    image: redis:5.0.14
    restart: unless-stopped
    # 项目 application.yml 的 redis 段没有 password 占位符，先不设 requirepass（仅本机开发环境）
    command: ["redis-server", "--appendonly", "yes", "--maxmemory", "64mb", "--maxmemory-policy", "allkeys-lru"]
    ports:
      - "127.0.0.1:26379:6379"
    volumes:
      - redis_data:/data
    mem_limit: 128m
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 12
    networks: [spring-learning]

  rabbitmq:
    image: rabbitmq:3.12-management
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
      # 不用 guest：RabbitMQ 的 guest 默认只允许 loopback 登录，跨容器会被拒
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USERNAME:-mall}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:?}
    ports:
      - "127.0.0.1:25672:5672"
      - "127.0.0.1:25673:15672"
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    mem_limit: 384m
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 15s
      timeout: 10s
      retries: 12
      start_period: 30s
    networks: [spring-learning]

  seata:
    image: seataio/seata-server:1.6.1
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
      # 不设 SEATA_IP：业务容器与 TC 同在 spring-learning，TC 注册容器 IP 即可达
    ports:
      - "127.0.0.1:28091:8091"
      - "127.0.0.1:27091:7091"
    volumes:
      - ./seata/config/application.yml:/seata-server/resources/application.yml:ro
    mem_limit: 384m
    depends_on:
      nacos:
        condition: service_healthy
    networks: [spring-learning]

networks:
  spring-learning:
    name: spring-learning

volumes:
  mysql_data:
  nacos_data:
  nacos_logs:
  redis_data:
  rabbitmq_data:
```

说明：

- **不部署 Zipkin / Sentinel 控制台**：项目 `SPRING_ZIPKIN_ENABLED=false` 关闭上报；Sentinel 控制台未起只会有连接告警，不影响业务。WSL 只有 5G 内存，中间件合计约 1.9G，再加四个服务 JVM 约 1.5G。
- **不设 `SEATA_IP`**：业务容器与 TC 同在 `spring-learning` 网络，TC 向 Nacos 注册容器 IP 即可被访问。
- **命名卷**未写 `name`，由 Compose 自动加项目前缀：`spring-learning_nacos_data` 等，与其他项目隔离；只有网络显式共享。
- **`name:` 与目录名保持一致**，后续不要随意改项目名，否则会挂载到新建的空卷上，表现为「Nacos 配置丢了」。

### 2.2 `.env`（权限 600）

```bash
cd /opt/infra/spring-learning
umask 077
printf 'MYSQL_ROOT_PASSWORD=%s\nRABBITMQ_USERNAME=mall\nRABBITMQ_PASSWORD=%s\n' \
  "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env
chmod 600 .env
```

密码用 hex（不含 `$`、空格等特殊字符），避免 Compose 插值问题。

### 2.3 Seata 配置

```bash
mkdir -p /opt/infra/spring-learning/seata/config
cp /opt/apps/spring-learning-api/_workspace/deploy/seata/config/application.yml \
   /opt/infra/spring-learning/seata/config/application.yml
```

（首次还没有 `_workspace` 时，从 Windows 本地仓库复制同名文件即可。）

### 2.4 启动与校验

```bash
cd /opt/infra/spring-learning
docker compose config -q          # 无输出即通过
docker compose up -d
docker compose ps                 # mysql/nacos/redis/rabbitmq 应为 healthy，seata 为 running
curl -s http://127.0.0.1:28848/nacos/v1/console/health/readiness   # 返回 OK
```

WSL 重启后容器若未自启，重新执行 `docker compose up -d`（已配置 `restart: unless-stopped`）。

---

## 三、Nacos 种子配置发布（必须在首次发布业务前做）

项目的 `spring.config.import` 使用 `optional:nacos:`，**Nacos 缺配置时服务不会在配置加载阶段报错，而是在创建 `JwtUtil` 时抛 `jwt.secretBase64 is required`**，容器无限重启。所以必须先发布三份配置到 `DEFAULT_GROUP`：

| dataId | 来源 | 说明 |
|---|---|---|
| `common-jwt.yaml` | `deploy/nacos-seed/common-jwt.yaml` | 把 `__JWT_SECRET__` 替换为随机 32 字节的 Base64 字符串 |
| `gateway-service.yaml` | `deploy/nacos-seed/gateway-service.yaml` | 网关鉴权白名单（热更新） |
| `order-service.yaml` | `deploy/nacos-seed/order-service.yaml` | 订单业务参数（热更新） |

推荐脚本（在 WSL 内执行，从已检出的仓库目录读取种子文件）：

```bash
python3 - <<'PY'
import base64, os, pathlib, urllib.parse, urllib.request

seed = pathlib.Path("/opt/apps/spring-learning-api/_workspace/deploy/nacos-seed")
secret = base64.b64encode(os.urandom(32)).decode()
files = {
    "common-jwt.yaml": (seed / "common-jwt.yaml").read_text(encoding="utf-8").replace("__JWT_SECRET__", secret),
    "gateway-service.yaml": (seed / "gateway-service.yaml").read_text(encoding="utf-8"),
    "order-service.yaml": (seed / "order-service.yaml").read_text(encoding="utf-8"),
}
for did, content in files.items():
    data = urllib.parse.urlencode(
        {"dataId": did, "group": "DEFAULT_GROUP", "type": "yaml", "content": content}
    ).encode()
    req = urllib.request.Request("http://127.0.0.1:28848/nacos/v1/cs/configs", data=data, method="POST")
    with urllib.request.urlopen(req, timeout=15) as r:
        print("POST", did, r.status, r.read().decode())
print("jwt secret len:", len(secret))
PY
```

验证：

```bash
curl -s "http://127.0.0.1:28848/nacos/v1/cs/configs?search=accurate&dataId=&group=&pageNo=1&pageSize=20"
# totalCount 应为 3
```

注意：密钥存在 Nacos 的 `nacos_data` 卷中；**若删除 infra 数据卷，必须重新执行一次本步骤**，否则四服务又会全部启动失败。

---

## 四、工作台配置

### 4.1 服务器与项目

- **服务器**：`local-wsl`（工作台自身就在 WSL 内，通过 `host.docker.internal:2222` 连 WSL 的 sshd，用户 `jsdawn`），并将工作台左下角「工作台所在服务器」设为它。
- **项目**：类型 `java`，仓库 `https://github.com/jsdawn/springLearningProject.git`，默认分支 `main`（公开仓库，无需 git 凭据）。
  - 若看到 `fatal: Remote branch mian not found in upstream origin`，是分支名拼错，改成 `main`。

### 4.2 根 pom 的产物名约定

根 `pom.xml` 已配置：

```xml
<build>
    <finalName>${project.artifactId}</finalName>
</build>
```

四个服务产物固定为 `gateway-service.jar`、`user-service.jar`、`product-service.jar`、`order-service.jar`（不带 `0.0.1-SNAPSHOT` 后缀）。升级版本只改 `<version>`，**流水线 `module_map` 和业务编排都不用改**。

### 4.3 流水线字段（环境 `test`）

| 字段 | 值 |
|---|---|
| 环境 | `test` |
| 部署目录 | `/opt/apps/spring-learning-api` |
| 构建镜像 | `maven:3.8-openjdk-8`（项目要求 JDK 8，不是 temurin-21） |
| 构建命令 | `mvn -B clean package -DskipTests -pl {modules} -am && rm -rf _jars && mkdir -p _jars && cp {module_jars} _jars/` |
| 构建内存限制 | `1g` |
| 产物路径 | `_jars` |
| 发布子目录 | 留空 |
| 健康检查 URL | `http://127.0.0.1:28080/actuator/health`（开启自动回切） |

### 4.4 `module_map`

```json
{
  "gateway": {"modules": ["gateway-service"], "health": "http://127.0.0.1:28080/actuator/health"},
  "user":    {"modules": ["user-service"],    "health": "http://127.0.0.1:28081/actuator/health"},
  "product": {"modules": ["product-service"]},
  "order":   {"modules": ["order-service"],   "health": "http://127.0.0.1:28083/actuator/health"}
}
```

- key（`gateway`/`user`/`product`/`order`）必须与业务编排里的 service 名一致；增量发布就是按它执行 `up -d --no-deps --force-recreate <服务>`。
- 模块写成字符串时，默认取路径末段 + `.jar`，配合根 pom 的 `finalName` 正好匹配。若之前写过显式 `"jar": "xxx-0.0.1-SNAPSHOT.jar"`，需改掉。
- `product-service` 没引 `spring-boot-starter-actuator`，不配 `health`，回退用流水线的网关健康检查。

---

## 五、业务自定义编排与 `deploy.env`

### 5.1 自定义编排内容（工作台「编排 → 自定义编排」）

发布时工作台会把它写入 `/opt/apps/spring-learning-api/docker-compose.yml`，并执行 `docker compose config -q` 校验。

```yaml
name: spring-learning-api
# 工作台自定义编排内容，发布时写入 /opt/apps/spring-learning-api/docker-compose.yml
# 依赖：
#   ./deploy.env            环境变量文件（首次手工创建，见下方清单）
#   ./current/_jars/*.jar   流水线每次发布切换的产物
# 前置：/opt/infra/spring-learning 已启动，外部网络 spring-learning 已存在
x-app: &app
  image: eclipse-temurin:8-jre
  restart: unless-stopped
  working_dir: /tmp
  env_file: ./deploy.env
  environment:
    TZ: Asia/Shanghai
    SPRING_ZIPKIN_ENABLED: "false"
  volumes:
    - ./current/_jars:/app:ro
  mem_limit: 384m
  networks: [spring-learning]

services:
  gateway:
    <<: *app
    command: ["java", "-Xms128m", "-Xmx256m", "-Dfile.encoding=UTF-8", "-jar", "/app/gateway-service.jar"]
    ports:
      - "28080:8080"

  user:
    <<: *app
    command: ["java", "-Xms128m", "-Xmx256m", "-Dfile.encoding=UTF-8", "-jar", "/app/user-service.jar"]
    ports:
      - "28081:8081"

  product:
    <<: *app
    command: ["java", "-Xms128m", "-Xmx256m", "-Dfile.encoding=UTF-8", "-jar", "/app/product-service.jar"]
    ports:
      - "28082:8082"

  order:
    <<: *app
    command: ["java", "-Xms128m", "-Xmx256m", "-Dfile.encoding=UTF-8", "-jar", "/app/order-service.jar"]
    ports:
      - "28083:8083"

networks:
  spring-learning:
    external: true
```

要点：

- 项目名 `spring-learning-api` 必须与 infra 的 `spring-learning` 不同（见 1.4）。改名后新容器名形如 `spring-learning-api-gateway-1`；如旧项目名容器还占着 28080~28083，需要先 `docker rm -f` 旧的四容器再发布。
- `working_dir: /tmp`：logback 日志写相对路径 `logs/`，`/app` 只读，放 `/tmp` 下可写。
- 用 `eclipse-temurin:8-jre`（JDK 8）；业务容器与中间件同网，`DB_HOST=mysql` 等直接走服务名，不需要 `network_mode: host`。
- 若想屏蔽 Sentinel 连接告警，可另加环境变量；非必需。

### 5.2 `/opt/apps/spring-learning-api/deploy.env`（首次手工创建，权限 600）

不进 git、不随发布覆盖。从 infra 的 `.env` 直接带出密码：

```bash
cd /opt/apps/spring-learning-api
umask 077
set -a; . /opt/infra/spring-learning/.env; set +a
cat > deploy.env <<EOF
DB_HOST=mysql
DB_PORT=3306
DB_NAME=mall_db
DB_USERNAME=root
DB_PASSWORD=$MYSQL_ROOT_PASSWORD
NACOS_SERVER_ADDR=nacos:8848
NACOS_GROUP=DEFAULT_GROUP
NACOS_NAMESPACE=
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0
RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=${RABBITMQ_USERNAME:-mall}
RABBITMQ_PASSWORD=$RABBITMQ_PASSWORD
RABBITMQ_VHOST=/
EOF
chmod 600 deploy.env
```

变量名与项目 `application.yml` 中的占位符一一对应；`RABBITMQ_USERNAME`/`PASSWORD` 必须与 infra 的 `.env` 一致。

---

## 六、首次发布与验证

### 6.1 发布

工作台流水线点发布（首次全选四个服务）。六个阶段（checkout → build → release → switch → restart → health）执行完后，等健康检查通过。

- **冷启动等待属正常**：单个 Spring Boot 启动约 13~22 秒，健康检查每 5 秒一次、最多 6 次。前几次会看到 `rc=52`（empty reply）或 `rc=56`（recv failure）+ `HTTP 000`，这是容器已占宿主端口但 JVM 还没监听完，之后变 `HTTP 200` 即成功。
- 若 6 次全失败：看 `docker ps -a`、`docker logs <容器>`，对照第八节排障。

### 6.2 表结构自动建好，种子数据需手工导入

- 三个带库服务（user/product/order）在 `application.yml` 中配置了：

  ```yaml
  spring:
    sql:
      init:
        mode: always
        encoding: UTF-8
        schema-locations: classpath:schema.sql
        data-locations: []
  ```

  因此每次启动都会执行各自 jar 内的 `schema.sql`（全部为 `CREATE TABLE IF NOT EXISTS`，幂等），**表会自动建好**；`data-locations: []` 明确排除了 `data.sql`，所以表里默认是空的。

- 首次发布成功后手工导入三份种子数据：

```bash
set -a; . /opt/infra/spring-learning/.env; set +a   # 取得 MYSQL_ROOT_PASSWORD
WS=/opt/apps/spring-learning-api/_workspace
for s in user-service product-service order-service; do
  docker exec -i spring-learning-mysql-1 \
    mysql --default-character-set=utf8mb4 -uroot -p"$MYSQL_ROOT_PASSWORD" mall_db \
    < "$WS/$s/src/main/resources/data.sql"
done
```

> 不要从 Windows/Git Bash 用管道或 heredoc 把含中文的 SQL 灌进容器（会按 Latin-1 转码成乱码）；用 `docker cp` 拷进容器后以 `utf8mb4` 执行，或像上面这样只走 WSL 内文件。
> `data.sql` 是普通 `INSERT`，重复执行会主键冲突，只在空表时导入一次即可；导入后包含 users 2 条（admin、alice，密码均为 `123456`）、products 2 条、orders 2 条及 RBAC 角色权限数据。

### 6.3 接口冒烟（经网关 28080）

```bash
# 健康检查
curl -s http://127.0.0.1:28080/actuator/health          # {"status":"UP"}

# 登录拿 token（admin / 123456）
curl -s -X POST http://127.0.0.1:28080/api/user/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}'

# 带 token 访问业务接口
curl -s -H "Authorization: Bearer <token>" "http://127.0.0.1:28080/api/user/users/page?pageNum=1&pageSize=10"
curl -s -H "Authorization: Bearer <token>" "http://127.0.0.1:28080/api/product/products/page?pageNum=1&pageSize=10"
curl -s -H "Authorization: Bearer <token>" "http://127.0.0.1:28080/api/order/orders/page?pageNumber=1&pageSize=10"
```

实测通过的链路（可作为验收清单）：

| 验证项 | 预期 |
|---|---|
| admin / alice 登录 | 200，返回 JWT |
| 未带 token 访问业务接口 | 业务码 401「未登录或Token无效」 |
| admin 查用户分页/详情、商品分页/详情、订单分页/详情、幂等令牌 | 200，中文与明细正常（订单分页参数是 `pageNumber`） |
| alice 访问 `users/page`、`users/1` | 业务码 403，提示缺少 `users:page` / `users:detail` |
| 注册新用户 → 登录 | 200 |
| 领幂等令牌 → 下单 | 200，库存 100 → 99；请求体 `userId` 以登录身份为准 |
| 同一幂等令牌重复下单 | 业务码 409「请勿重复提交」 |
| 取消订单 | 200，状态变 2；**按设计不回补库存**（仅 `closeExpiredOrder` 走恢复逻辑） |
| 注销后旧 token 再访问 | 业务码 401（Redis 黑名单生效） |

---

## 七、日常增量发布与回滚

- 改单个服务代码后，发布时只勾选对应服务即可增量发布：只构建该模块、只重建该服务容器，其他服务沿用上一个成功 release 的产物（release 目录始终是全量快照）。注意：**如果同时勾选全部四个服务，四个容器都会重建，健康检查会经历一次完整冷启动等待**。
- release 目录按时间戳存放在 `/opt/apps/spring-learning-api/releases/`，`current` 软链原子切换；健康检查失败时工作台自动回切到上一个成功版本并重建容器。
- 不要通过工作台流水线部署工作台自身（会重建工作台容器导致任务中断）。
- 常用排查命令（WSL 内）：

```bash
docker ps -a --format '{{.Names}}\t{{.Status}}\t{{.Ports}}'
docker logs --tail 100 spring-learning-api-gateway-1
ls -l /opt/apps/spring-learning-api/current/_jars/
ss -ltnp | grep -E '2808[0-9]|23306|28848|26379|2567[23]|2809[01]'
```

---

## 八、踩坑记录

| 现象 | 原因 | 处理 |
|---|---|---|
| `docker compose config -q` 报 `required variable MYSQL_ROOT_PASSWORD is missing a value` | infra 目录没有 `.env`，或变量缺失 | 按 2.2 在 `/opt/infra/spring-learning` 生成 `.env` |
| 首次克隆报 `Remote branch mian not found in upstream origin` | 工作台项目默认分支拼错 | 改为 `main` |
| 四服务反复重启，日志 `IllegalArgumentException: jwt.secretBase64 is required` | Nacos 里没有任何配置，`optional:nacos` 不报错但 `JwtUtil` 初始化失败 | 按第三节发布三份种子配置（含随机 JWT 密钥），容器会自动恢复 |
| 健康检查 `rc=52/56`、`HTTP 000` 重试几次后 200 | 冷启动窗口（容器已占端口，JVM 未监听完） | 正常现象；长期 000 再查 `docker logs` |
| 编排项目名与 infra 同名 `spring-learning` | infra 容器被混入同一 Compose 项目，全量发布 `--remove-orphans` 会误删中间件 | 业务编排顶层改为独立名 `spring-learning-api`；旧容器先 `docker rm -f` 释放端口再发布 |
| 流水线找不到 jar 或 jar 名随版本变化 | 默认产物名含版本号 | 根 pom 已配 `<finalName>${project.artifactId}</finalName>`，`module_map` 不再写 `jar` |
| 容器名/Mount 指向旧版本 | `current` 软链在 `--force-recreate` 时才会重新解析 | 正常发布流程即重建；手工切线后记得 `up -d --force-recreate` |
| 重启 WSL 后容器 Exited | systemd 未拉起 dockerd 或 compose 未 `restart` | infra 与业务均配 `restart: unless-stopped`；重启后 `docker compose up -d` 一次 |
| Nacos 配置全没了 | 删了 `nacos_data` 卷或改了 infra 项目名 | 重新执行第三节种子发布 |
| 中文种子数据乱码 | 从 Windows 管道向 `docker exec -i mysql` 灌含中文 SQL | 用 `docker cp` 进容器后容器内 `mysql --default-character-set=utf8mb4` 执行，或 WSL 内直接读文件（见 6.2） |

---

## 九、与仓库自带部署编排的关系

仓库 `deploy/` 下是面向 GHCR + 生产服务器的编排/流水线（`docker-compose.prod.yml`、`docker-compose.ghcr.yml`、`.github/workflows/*`），由 GitHub 托管 runner 执行；本指南是**面向本机 WSL + 部署工作台**的另一套部署路径，两套文件互不依赖：

- 仓库侧只保留 `finalName` 这个对两边都有利的构建约定；
- WSL 侧编排与密钥存 `/opt/infra/spring-learning` 与 `/opt/apps/spring-learning-api`（部署目录中被 `.gitignore` 忽略的 `deploy/.deployed-version` 等均不涉及）；
- 工作台数据库里保存流水线配置与自定义编排内容，作为本机部署的事实来源。
