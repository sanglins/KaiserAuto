# KaiserAuto（编译发布分支）

本仓库 `main` 分支只保存**编译后的发布产物**；源码请查看 [`next.js`](/../../tree/next.js) 分支。

## 发布产物

| 文件 | 说明 |
| --- | --- |
| `release/kaiserauto-go-1.15.2-20261222-130000.tar.gz` | KaiserAuto Go 1.15.2 发布包（Linux/amd64 静态二进制，内嵌前端静态资源、SQL 与离线 IP 库） |
| `release/kaiserauto-go-1.15.2-20261222-130000.tar.gz.sha256` | 对应 SHA-256 校验和 |

## 快速使用

```bash
tar -xzf release/kaiserauto-go-1.15.2-20261222-130000.tar.gz -C /opt/kaiserauto
cd /opt/kaiserauto/kaiserauto-go-1.15.2
cp .env.example .env && chmod 600 .env && vi .env   # 至少填写 ADMIN_PASS / JWT_SECRET / MCP_API_KEY
bash start.sh
curl -s http://127.0.0.1:3300/api/health
```

包内 `DEPLOY.md` 有完整部署、MySQL 建表、升级与回滚说明；运行依赖仅 Linux x86_64，无需 Node.js。

## 校验

```bash
sha256sum -c release/kaiserauto-go-1.15.2-20261222-130000.tar.gz.sha256
# 期望：069f709c7d54fa8264682ce146695a3d8b29091ae9be50ae078b8e4260bac299
```
