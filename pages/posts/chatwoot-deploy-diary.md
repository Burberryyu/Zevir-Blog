---
title: Chatwoot 部署日记
date: 2026-05-20 18:00:00
duration: 5min
art: random
---

## 背景

最近准备自部署 `Chatwoot`，这里记录一下部署过程和关键配置。

## 环境信息

- OS:
- Docker:
- Docker Compose:
- Domain:
- SSL:

## 部署步骤

### 1. 准备目录

```bash
mkdir -p /opt/chatwoot
cd /opt/chatwoot
```

### 2. `.env`

下面内容我后面自己补：

```bash

```

### 3. `docker-compose.yml` / `docker-compose.yaml`

下面内容我后面自己补：

```yml

```

### 4. 初始化

```bash
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

### 5. 启动

```bash
docker compose up -d
```

## 遇到的问题

### 问题 1

- 现象：
- 原因：
- 解决：

### 问题 2

- 现象：
- 原因：
- 解决：

## 验证

- 页面访问：
- 邮件发送：
- 登录注册：
- Webhook / 渠道：

## 总结

这次部署里最关键的是：

1. 
2. 
3. 
