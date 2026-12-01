# 11-02 Compose 与秘密管理

## 本篇目标

用 Docker Compose 在本机一键拉起应用和数据库，理解卷（持久化）和网络（服务如何互访），并建立一条硬规则：秘密不进镜像、不进 Git，只在运行时注入。

## 核心模型

Compose 用一份 YAML 描述**一组**容器如何构建、连接、挂载和重启。开发环境和小型单机部署非常适合它。它不是完整的集群编排（那是 Kubernetes 一类工具的工作），但对一个人的产品往往已经够用很久。

- **网络：** Compose 默认给这个项目一个专用网络，服务可以用服务名作为主机名互相访问，例如应用把数据源写成 `jdbc:postgresql://db:5432/shop`。
- **卷：** 把持久数据放在命名卷或绑定挂载的主机目录里，这样删容器不会丢数据库文件。代码热重载常用绑定挂载；数据库数据用命名卷更稳妥。
- **秘密：** 密码、令牌、私钥只通过环境或运行时文件提供。`.env` 文件如果包含真秘密，必须写进 `.gitignore`，并提供一份 `.env.example` 只含变量名和假值。

## 详解与例子

### 一份开发用的 compose 文件

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: shop
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - shop-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop -d shop"]
      interval: 5s
      timeout: 5s
      retries: 10
    ports:
      - "127.0.0.1:5432:5432"

  app:
    build: .
    depends_on:
      db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/shop
      SPRING_DATASOURCE_USERNAME: shop
      SPRING_DATASOURCE_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    ports:
      - "8080:8080"

secrets:
  db_password:
    file: ./secrets/db_password.txt

volumes:
  shop-db:
```

要点：

- 数据库端口只绑到 `127.0.0.1`，避免笔记本在局域网里把 PostgreSQL 暴露给所有人。若你清楚风险再改。
- `depends_on` 加上健康检查，减少「应用起来时数据库还不能接连接」的竞态。
- 密码通过 secret 文件注入。应用要能读这个文件（Spring 可用自定义配置，或在入口脚本里导出环境变量）。若你在极早期用环境变量 `POSTGRES_PASSWORD`，仍然不要把真实值写进 YAML 并提交。

更简单的入门写法（仅限本地练习，且 `.env` 被忽略）是用环境变量：

```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

对应的 `.env` 不入库。在仓库里放：

```dotenv
# .env.example
POSTGRES_PASSWORD=change-me
```

### 卷的两种形态

- **命名卷：** 由引擎管理，适合数据库文件。备份时要按官方建议的方式（例如对 PostgreSQL 用逻辑备份或规定的文件备份流程），不要随便拷正在运行的数据目录并指望一定完整。
- **绑定挂载：** `./config:/app/config:ro` 把主机配置以只读方式放进容器，便于改配置而不改建镜像。权限和路径在 Linux 上很直接，要注意用户 ID 是否与容器内用户一致。

`docker compose down` 默认不一定删除命名卷（删除容器和网络）。要删数据需显式删卷，且这是破坏性操作。

### 网络

同一 Compose 项目里的服务默认在同一网络，用服务名解析。应用不要使用 `localhost` 去连旁边的数据库容器——那是容器自己的本地回环，不是邻居。应使用 `db` 这种服务名。

你也可以声明外部网络，把新服务接到已有的代理上。入门先用默认网络。

### 秘密清单

永远不要：

- 把密码写在 Dockerfile、镜像层、公开的 compose 示例、CI 的公开日志里。
- 为了调试把生产密钥拍进截图或发给 AI。
- 用同一组生产密码当本地开发密码，还写进仓库历史。

发现已经提交：先轮换秘密，再从仓库历史中清除（见第 1 章）。仅仅在后续提交里删掉文件是不够的。

### 开发与生产的差异要写明

同一份 Compose 可以有覆盖文件，例如 `compose.yaml` 加 `compose.prod.yaml`。生产中通常：不把数据库端口发布到宿主机公网、使用事先构建并打上 SHA 标签的镜像而不是在服务器上 `build: .`、秘密来自只有部署用户能读的文件或密钥服务、重启策略和资源限制更严格。

不要把开发用的调试端口、默认密码和 `spring.profiles.active=dev` 带到生产。用明确的环境名称和检查清单，比指望「这两份 YAML 看起来差不多」更安全。

## 常见误区

- **在应用容器里用 `localhost:5432` 连接数据库服务。** 应使用服务名。
- **数据库数据写在容器可写层，然后 `down` 或重建后发现库空了。**
- **为图方便把 `5432` 发布到 `0.0.0.0` 并且使用弱密码。**
- **把含真实密码的 `.env` 提交到 Git。**
- **认为有了容器就可以不再做数据库备份。**

## 练习

1. 用 Compose 拉起一个 PostgreSQL（不必立刻接上完整业务）。从主机用客户端连到 `127.0.0.1:5432`，创建一张表，`docker compose down` 再 `up`，确认数据还在。然后理解删卷命令的破坏性（在练习项目里做，不要对着真实数据）。
2. 把应用连接串从错误的 `localhost` 改成服务名，观察两种写法的不同失败现象。
3. 写一份 `.env.example` 和 `.gitignore` 规则，确保 `.env` 和 `secrets/` 不会入库。
4. 检查你的练习镜像历史或 Dockerfile，确认没有密码字面量。

## 小结

Compose 用网络把服务名连起来，用卷把数据留下，用运行时注入把秘密挡在镜像和仓库之外。下一篇把测试和构建交给 GitHub Actions，并走出一条能重复执行的发布路径。

下一篇：[GitHub Actions 与部署](11-03-GitHub-Actions与部署.md)。
