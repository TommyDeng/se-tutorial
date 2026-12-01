# 11-01 镜像、容器与 Dockerfile

## 本篇目标

分清镜像和容器，理解镜像是分层叠起来的只读模板。能逐行读懂一个 Java 应用的 Dockerfile，并会用多阶段构建把编译工具留在构建阶段、不带进运行镜像。

## 核心模型

- **镜像（image）：** 只读的打包结果，包含文件系统快照、默认环境、启动命令和元数据。它由一层层（layer）组成，每条会改变文件系统的 Dockerfile 指令通常产生新层。层可以被不同镜像共享。
- **容器（container）：** 镜像的一次运行实例，加上可写层、隔离的进程空间、网络和资源限制。删除容器默认不会改镜像。数据若只写在容器可写层里，容器删了数据也就没了——持久数据要用卷。
- **仓库（registry）：** 存放和分发镜像的地方，例如 Docker Hub 或你自己的仓库。

Dockerfile 是构建镜像的配方。构建时引擎按指令顺序执行，并尽可能用缓存。**指令顺序会影响缓存命中**：经常变的内容应放在后面，很少变的依赖安装放在前面。

## 详解与例子

### 常用操作

```bash
docker image ls
docker container ls -a
docker build -t shop-app:1.0 .
docker run --rm -p 8080:8080 shop-app:1.0
docker logs <container>
docker exec -it <container> bash   # 镜像里若没有 bash，可试试 sh
```

`-p 8080:8080` 表示把主机的 8080 映射到容器的 8080。容器内应用应监听 `0.0.0.0`，而不是只监听 `127.0.0.1`，否则外面仍然访问不到。`--rm` 让容器退出后自动删除（仍不代替对卷的管理）。

### 逐行读一个不理想、但好懂的 Dockerfile

```dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY . .
RUN ./mvnw -q -DskipTests package
EXPOSE 8080
CMD ["java", "-jar", "target/shop-0.0.1-SNAPSHOT.jar"]
```

- `FROM`：基础镜像。这里用带 JDK 的镜像，体积较大，还包含构建工具。标签要明确，避免只写 `latest` 而不知道构建时实际是哪一版。
- `WORKDIR`：之后的命令在这个目录执行，不存在则创建。
- `COPY . .`：把构建上下文（通常是当前项目目录，受 `.dockerignore` 限制）拷进镜像。这一步很容易把 `.git`、本地密钥、`target` 垃圾拷进去，所以必须配 `.dockerignore`。
- `RUN`：在构建时执行，产生一层。这里在镜像里编译。
- `EXPOSE`：文档性声明容器意图使用的端口，并不会真的向主机发布端口。发布靠 `docker run -p` 或 Compose。
- `CMD`：容器默认启动命令。JSON 数组形式不会经过 shell，信号传递更直接。若用字符串形式，会经过 shell。`ENTRYPOINT` 与 `CMD` 的分工是：前者常作为固定入口，后者作为默认参数；入门时先保证只有一个清楚的启动命令。

这个文件能用，但有两个明显问题：运行镜像里带着整个 JDK 和源代码；每次改一行 Java 代码都可能让依赖下载和编译缓存失效方式不理想。用多阶段构建来改进。

### `.dockerignore`

至少忽略：

```gitignore
.git
.idea
target
*.md
.env
*.pem
.ssh
```

忽略得当，构建更快，也减少把秘密或无用文件打进镜像的风险。

### 多阶段构建

```dockerfile
FROM eclipse-temurin:17-jdk AS build
WORKDIR /src
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN ./mvnw -q -DskipTests dependency:go-offline
COPY src src
RUN ./mvnw -q -DskipTests package

FROM eclipse-temurin:17-jre
WORKDIR /app
RUN groupadd --system app && useradd --system --gid app app
COPY --from=build /src/target/shop-0.0.1-SNAPSHOT.jar /app/app.jar
USER app
EXPOSE 8080
CMD ["java", "-jar", "/app/app.jar"]
```

解释：

- 第一阶段用 JDK 编译。先只复制 `pom.xml` 和 Maven wrapper，下载依赖，再复制源码。源码改动时不必每次重下全部依赖（前提是依赖文件未变）。
- 第二阶段只用 JRE，镜像更小，攻击面更小。
- `--from=build` 只把 jar 拷过来，源码和 Maven 缓存留在构建阶段，不会出现在最终镜像里。
- 用非 root 用户运行应用，是基本硬化。被突破后至少不是容器内的超级用户（仍要配合其他隔离，不是万能）。

构建与运行：

```bash
docker build -t shop-app:1.0 .
docker run --rm -p 8080:8080 shop-app:1.0
```

生产环境还会设置内存、健康检查、只读根文件系统等，第一版先把「非 root、JRE、多阶段、.dockerignore」做到。

### 构建时不要把秘密作为层

```dockerfile
# 错误：密钥会留在镜像某一层，即使后面删除文件也可能被还原
ENV DB_PASSWORD=super-secret
COPY id_rsa /app/id_rsa
```

镜像会被推送到仓库、被拉到多台机器、被误设为公开。秘密应在**运行时**注入：环境变量、由编排工具挂载的文件、或专门的密钥服务。构建若需要私有依赖，使用构建期的临时密钥机制（BuildKit 的 secret 挂载），不要 `COPY` 进层。下一篇继续讲运行时注入。

## 常见误区

- **把容器当「会永久保存文件的小虚拟机」。** 可写层是临时的。
- **最终镜像用 JDK + 全部源码。** 体积和安全性都差。
- **标签只用 `latest`。** 难以回溯哪一次构建在生产里。
- **应用听在 `127.0.0.1`，然后奇怪为什么端口映射无效。**
- **在 Dockerfile 里写密码。**

## 练习

1. 为一个最小的 Spring Boot 或即便是 `BusyBox` 练习项目写 `.dockerignore` 和多阶段 Dockerfile（若暂无 Java 项目，可用一个静态文件加一个小 HTTP 服务镜像完成同样的分层思考）。
2. 解释为什么先复制 `pom.xml` 再复制 `src` 有利于缓存。
3. 构建完成后，用 `docker image ls` 对比单阶段与多阶段的镜像大小（若你两种都构建了）。
4. 指出下面做法的问题：`COPY .env /app/.env` 然后把镜像推到公开仓库。

## 小结

镜像是分层的只读模板，容器是它的运行实例。Dockerfile 按顺序产生层，缓存与安全都依赖于你复制什么、何时复制。多阶段构建让最终镜像只留下运行所需。下一篇用 Compose 把应用和数据库一起拉起来，并认真对待秘密和持久化。

下一篇：[Compose 与秘密管理](11-02-Compose与秘密管理.md)。
