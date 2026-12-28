# 在本地运行旅行地图后端

后端使用 Node.js、Express 和 MySQL。以下步骤只启动 API 服务，地图页面需要单独提供静态文件服务。

## 准备数据库

在本地 MySQL 中选中一个空的开发数据库，执行下面的建表示例。字段与 [server.js](server.js) 中的查询和写入语句对应。

```sql
CREATE TABLE places (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    lat DECIMAL(10, 7) NOT NULL,
    lng DECIMAL(10, 7) NOT NULL,
    info TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) DEFAULT CHARSET=utf8mb4;
```

## 配置并启动

1. 将 [`.env.example`](.env.example) 复制为同目录下的 `.env`，填入本地的 `DB_HOST`、`DB_PORT`、`DB_USER`、`DB_PASSWORD` 和 `DB_NAME`。示例端口为 `3307`，请按实际监听端口填写。数据库名要与上一步一致。
2. 在仓库根目录打开终端，进入后端目录，安装依赖并测试连接。

   ```sh
   cd backend
   npm ci
   node test-db.js
   ```

3. 看到“MySQL 连接成功！”后，在同一目录运行 `node server.js`。服务监听端口 `3000`。

## 验证服务

在浏览器中依次打开以下地址。

| 地址 | 预期结果 |
| --- | --- |
| [GET /api/hello](http://localhost:3000/api/hello) | 返回 `status` 为 `"ok"` 的 JSON，说明 Express 服务已启动 |
| [GET /api/places](http://localhost:3000/api/places) | 从 MySQL 读取地点。空表应返回 `{"success":true,"count":0,"data":[]}` |

如果第一个接口正常，第二个返回“查询地点失败”，先检查 `.env` 选中的数据库是否包含 `places` 表。[连接测试](test-db.js) 只执行 `SELECT 1`，不会检查表结构。

如果两个接口都正常，地图页却提示加载失败，检查浏览器网络面板中的 `/api/places` 请求。页面使用相对路径，静态站点需要把 `/api/` 请求原样转发至后端，返回 JSON。
