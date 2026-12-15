# Day 2 笔记：环境、SQL 理解、知识来源

## 一、今天装的东西，以后怎么打开

| 工具 | 用途 | 下次怎么打开 |
|---|---|---|
| **Docker (docker.io)** | 跑 sqli-labs 靶场容器 | `sudo systemctl start docker`（已设为开机自启，一般不用手动启） |
| **sqli-labs 容器**（acgpiano/sqli-labs） | SQL 注入练习靶场 | 容器如果还在：`sudo docker start sqli-lab`；如果被删了：`sudo docker run -dt --name sqli-lab -p 127.0.0.1:8081:80 acgpiano/sqli-labs:latest`，浏览器打开 `http://127.0.0.1:8081`，先点 **Setup/reset Database** |
| **MariaDB** | 本地数据库，手工练 SQL 语法 | `sudo systemctl start mariadb && sudo mariadb` |
| **Burp Suite + FoxyProxy**（第一天装的，今天继续用） | 抓包、改包、重放请求 | 打开 Burp → 开 Proxy intercept；浏览器里切换 FoxyProxy 到 Burp 那个代理配置 |

常用命令速查：

```bash
# 启动 docker 服务
sudo systemctl start docker

# 看当前有哪些容器，哪些在跑
sudo docker ps -a

# 已存在的容器直接启动（比重新 run 快，数据也保留）
sudo docker start sqli-lab

# 本地 MariaDB
sudo systemctl start mariadb && sudo mariadb
```

---

## 二、我对 SQL 数据库的理解

SQL 管理着许多的**库（database）**，每个库中可以有许多的**表（table）**，每一个表可以有许多的**列（column）**。

> 补充一点今天学到的，方便以后对照：一张表里，"列"是固定的结构（比如 `users` 表有 `id`、`username`、`password` 三列），"行"是具体的一条条数据（比如一个用户对应一行）。`information_schema` 这个库比较特殊，它自己不存业务数据，存的是"库、表、列都叫什么名字"这类结构信息，所以想知道某个库里有哪些表、某张表有哪些列，查的就是它。

### SQL 知识网站
- https://www.w3schools.com — SQL 语法速查、在线练习
- https://github.com/MariaDB/Server — MariaDB 源码仓库
- https://portswigger.net/web-security/sql-injection — SQL 注入专题教程 + 实验靶场

---

## 三、与 Gemini 对话整理（可操作要点）

### 1. `LIMIT`：限制返回行数、翻页
- `LIMIT N`：只取前 N 条
- `LIMIT M, N`：跳过前 M 条，再取 N 条（MySQL/MariaDB 写法）
- 标准写法 `LIMIT N OFFSET M`，意思一样，更通用
- 不同数据库写法不同：SQL Server 用 `TOP` 或 `OFFSET...FETCH`，Oracle 12c 以后用 `FETCH FIRST...ROWS ONLY`
- 坑点：翻页翻到很后面（比如第 10 万页）会很慢，这叫"深分页"问题，暂时不用深究，知道有这回事就行

### 2. `information_schema`：数据库的"说明书"
- 它是一个只读的系统库，存的是库、表、列、索引这些**结构信息**，不是业务数据
- 常见坑：查 `information_schema.columns` 时如果不加 `table_schema` 限定，会把**所有库**里同名的表/列全部查出来，容易看花眼
- 另一个坑：想查"columns 这张表本身长什么样"，不能在自己的库（比如 `lab`）下面找，因为 `columns` 属于 `information_schema` 库，要写成：
  ```sql
  select * from information_schema.columns where table_schema='information_schema' and table_name='columns';
  ```
- `table_schema`、`table_name`、`column_name` 都是 `information_schema.columns` 这张表自己的列名，可以直接当字段用

### 3. 版本查询 & MariaDB 和 MySQL 的关系
- `VERSION()` 查当前数据库版本，不同数据库写法不同（SQL Server 用 `@@VERSION`，SQLite 用 `sqlite_version()`）
- MariaDB 是 MySQL 创始人另起的开源分支，协议和基础语法基本兼容；Debian、Kali 这类发行版默认装的就是 MariaDB 而不是 MySQL

### 4. `GROUP_CONCAT`：把多行拼成一行
- 作用：把一列里的多行值合并成一个字符串，默认用逗号 `,` 分隔
- 支持 `DISTINCT` 去重、`ORDER BY` 排序、`SEPARATOR` 自定义分隔符
- 不加 `GROUP BY` 的话，会把整列直接合并成一行——这正是注入时一次性把所有表名/列名/数据拼出来显示的原理
- 有长度上限（默认通常 1024 字节），太长会被截断，需要时可以调 `group_concat_max_len`

### 5. 引号规则 & 报错里的闭合线索
- MySQL/MariaDB 默认配置下，字符串里 `"` 内可以直接放 `'`，`'` 内可以直接放 `"`，互不冲突；只有**同类**引号嵌套（比如 `'` 里面还要放 `'`）才需要转义 `\` 或连写两个
- 报错信息里 `near '...'` 外层的那对单引号，是报错格式自己加的包裹符号，用来框出"语法解析到这里出错了"的那一小段，不是数据库里原本就有的引号
- 靶场判断闭合方式的思路：输入 `"` 报错、输入 `'` 正常，说明后端很可能是用双引号包裹参数（比如 `("...")`），要按实际的包裹方式去闭合，并用注释符处理掉后面多余的部分（比如原语句里的 `LIMIT 0,1`）

### 6. 本地启动命令拆解：`sudo systemctl start mariadb && sudo mariadb`
- 前半句 `sudo systemctl start mariadb`：在后台把 MariaDB 服务启动起来
- `&&`：前一条命令成功了才执行后面那条
- 后半句 `sudo mariadb`：打开 MariaDB 自带的命令行客户端，进去之后就能敲 SQL 语句了
