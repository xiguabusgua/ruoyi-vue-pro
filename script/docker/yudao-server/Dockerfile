## 第一阶段：使用 Maven 构建项目
FROM maven:3.8-openjdk-8 AS builder

# 设置工作目录
WORKDIR /app

# 复制项目文件
COPY ../../../pom.xml .
COPY ../../../yudao-dependencies /app/yudao-dependencies
COPY ../../../yudao-framework /app/yudao-framework
COPY ../../../yudao-module-system /app/yudao-module-system
COPY ../../../yudao-module-infra /app/yudao-module-infra
COPY ../../../yudao-server /app/yudao-server

# 使用 Maven 构建，跳过测试
RUN mvn clean install -Dmaven.test.skip=true

## 第二阶段：构建运行时镜像
FROM eclipse-temurin:8-jre

## 创建目录，并使用它作为工作目录
RUN mkdir -p /yudao-server
WORKDIR /yudao-server

## 将后端项目的 Jar 文件，复制到镜像中
COPY --from=builder /app/yudao-server/target/yudao-server.jar app.jar

## 设置 TZ 时区
ENV TZ=Asia/Shanghai
## 设置 JAVA_OPTS 环境变量，可通过 docker run -e "JAVA_OPTS=" 进行覆盖
ENV JAVA_OPTS="-Xms512m -Xmx512m -Djava.security.egd=file:/dev/./urandom"

## 应用参数
ENV ARGS=""

## 暴露后端项目的 48080 端口
EXPOSE 48080

## 启动后端项目
CMD java ${JAVA_OPTS} -jar app.jar $ARGS
