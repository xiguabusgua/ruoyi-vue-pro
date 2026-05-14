# Docker 部署指南

## 前置条件
- 已安装 Docker 和 Docker Compose

## 快速开始

### 1. 构建并启动所有服务
```bash
cd /workspace/script/docker
docker compose --env-file docker.env up -d
```

### 2. 访问系统
- 管理后台：http://localhost:8080
- API 服务：http://localhost:48080

### 3. 数据库信息
- 主机：localhost:3306
- 数据库：ruoyi-vue-pro
- 用户名：root
- 密码：123456

### 4. 常用命令
```bash
# 查看服务状态
docker compose ps

# 查看服务日志
docker compose logs -f

# 停止服务
docker compose stop

# 启动服务
docker compose start

# 重启服务
docker compose restart

# 停止并删除容器
docker compose down
```

## 目录结构
```
/workspace/script/docker/
├── Docker-HOWTO.md          # 本文档
├── docker-compose.yml       # Docker Compose 配置
├── docker.env               # 环境变量配置
├── yudao-server/            # 后端服务配置
│   └── Dockerfile
└── yudao-ui-admin/          # 前端管理后台配置
    ├── Dockerfile
    ├── .dockerignore
    └── nginx.conf
```
