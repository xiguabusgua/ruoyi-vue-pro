# Docker 部署指南

## 前置条件
- 已安装 Docker 和 Docker Compose
- 已安装 Java 8 和 Maven（用于构建后端项目）

## 部署方案

### 🚀 方案一：后端+数据库+Redis（推荐）

此方案包含后端服务、MySQL 和 Redis，适合先部署后端进行测试。

#### 1. 构建后端项目
首先在项目根目录构建后端 jar 包：
```bash
cd /workspace
mvn clean install -Dmaven.test.skip=true
```

#### 2. 启动 Docker 服务
```bash
cd /workspace/script/docker
docker compose --env-file docker.env up -d
```

#### 3. 验证部署
```bash
# 查看服务状态
docker compose ps

# 查看服务日志
docker compose logs -f
```

#### 4. 访问后端 API
- 后端服务：http://localhost:48080

### 📦 方案二：完整系统（包含前端）

要部署完整的系统（包含前端管理后台），需要：

1. 获取完整的前端项目代码
2. 将前端代码放入 `./yudao-ui-admin/` 目录
3. 取消 [docker-compose.yml](file:///workspace/script/docker/docker-compose.yml) 中 `admin` 服务的注释
4. 执行方案一的步骤

## 服务信息

| 服务 | 容器名 | 端口 | 说明 |
|-----|-------|------|-----|
| MySQL | yudao-mysql | 3306 | 数据库服务 |
| Redis | yudao-redis | 6379 | 缓存服务 |
| 后端 API | yudao-server | 48080 | Java 后端服务 |
| 前端管理 | yudao-admin | 8080 | 管理后台界面（可选） |

## 数据库信息
- 主机：localhost:3306
- 数据库：ruoyi-vue-pro
- 用户名：root
- 密码：123456

## 常用命令
```bash
# 查看服务状态
docker compose ps

# 查看所有服务日志
docker compose logs -f

# 查看特定服务日志
docker compose logs -f server
docker compose logs -f mysql

# 停止服务
docker compose stop

# 启动服务
docker compose start

# 重启服务
docker compose restart

# 停止并删除容器（保留数据）
docker compose down

# 停止并删除容器及数据卷（谨慎使用）
docker compose down -v

# 重新构建并启动
docker compose up -d --build
```

## 目录结构
```
/workspace/script/docker/
├── Docker-HOWTO.md          # 本文档
├── docker-compose.yml       # Docker Compose 配置
├── docker.env               # 环境变量配置
├── yudao-server/            # 后端服务配置
│   ├── Dockerfile           # 使用预构建 JAR 包的版本（推荐）
│   └── Dockerfile.build     # 多阶段构建版本
└── yudao-ui-admin/          # 前端管理后台配置（待完善）
    ├── Dockerfile
    ├── .dockerignore
    └── nginx.conf
```

## 注意事项
1. **首次部署**：首次启动 MySQL 会自动初始化数据库，需要等待 1-2 分钟
2. **构建顺序**：必须先使用 Maven 构建后端项目，再启动 Docker 服务
3. **自定义配置**：可通过修改 [docker.env](file:///workspace/script/docker/docker.env) 自定义环境变量
4. **前端部署**：前端管理后台需要单独获取代码并配置
5. **数据持久化**：MySQL 和 Redis 数据通过 Docker volumes 持久化，删除容器不会丢失数据
