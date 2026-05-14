# 使用包含 Maven 的镜像作为构建阶段
FROM maven:3.8-openjdk-8 AS builder

# 设置工作目录
WORKDIR /app

# 复制整个项目到构建环境
COPY ../../. /app/

# 构建项目，跳过测试
RUN mvn clean package -Dmaven.test.skip=true

# 使用运行时镜像
FROM eclipse-temurin:8-jre

# 创建应用目录
RUN mkdir -p /yudao-server
WORKDIR /yudao-server

# 从构建阶段复制构建好的 JAR 包
COPY --from=builder /app/yudao-server/target/yudao-server.jar app.jar

# 设置时区
ENV TZ=Asia/Shanghai

# JVM 参数
ENV JAVA_OPTS="-Xms512m -Xmx512m -Djava.security.egd=file:/dev/./urandom"

# 应用参数
ENV ARGS=""

# 暴露端口
EXPOSE 48080

# 启动应用
CMD java ${JAVA_OPTS} -jar app.jar ${ARGS}
