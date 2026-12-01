# 11 Docker 与持续集成/持续交付

容器把应用和它的运行时依赖打成可重复的镜像，让「在我机器上能跑」变成「用同一份镜像在测试和生产跑」。持续集成（Continuous Integration，CI）在每次改动上自动跑测试和检查；持续交付（Continuous Delivery，CD）让发布变成可重复的流水线，而不是手写一串记不清的步骤。

这一章从镜像和容器的模型讲起，逐行读懂 Dockerfile，再讲多阶段构建、Compose、卷与网络，以及为什么秘密不能写进镜像。然后用 GitHub Actions 串起测试、构建和发布，并给出把 Spring Boot 应用部署上线的一条务实路径。

## 本章目录

1. [镜像、容器与 Dockerfile](11-01-镜像容器与Dockerfile.md)
2. [Compose 与秘密管理](11-02-Compose与秘密管理.md)
3. [GitHub Actions 与部署](11-03-GitHub-Actions与部署.md)
