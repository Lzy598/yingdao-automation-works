# 作品二：订单管理系统（MySQL + 影刀）

> **简历写法：**
> "设计并实现了MySQL订单管理系统，包含完整的数据库表结构设计、增删改查功能、销售报表统计。通过影刀数据库指令实现订单的自动录入、查询、导出，并自动生成日销售报表。"

## 🛠 涉及技能
- MySQL数据库设计（建库建表、主键外键、索引）
- SQL增删改查（INSERT、SELECT、UPDATE、DELETE）
- 聚合统计（GROUP BY、COUNT、SUM）
- 影刀"数据库连接"和"执行SQL"指令
- 数据导出到Excel

## 目录结构
```
02-订单管理系统/
├── 建表脚本.sql             ← 创建数据库和表的SQL
├── 测试数据.sql             ← 插入测试数据的SQL
├── 影刀流程说明.md           ← 影刀操作步骤
├── README.md               ← 本说明文件
```

---

## 第一部分：MySQL数据库搭建

### 第1步：打开MySQL命令行

**方式A（用HeidiSQL）：**
1. 打开 HeidiSQL
2. 左下角点 **"新建"**
3. 主机IP：`127.0.0.1`
4. 用户：`root`
5. 密码：`root123`（或你自己设的密码）
6. 端口：`3306`
7. 点 **"打开"**

**方式B（用命令行）：**
1. 按 `Win+R` → 输入 `cmd` → 回车
2. 输入：
```bash
mysql -u root -p
```
3. 输入密码 `root123` → 回车

### 第2步：创建数据库和表

在 `02-订单管理系统` 文件夹里新建文件 `建表脚本.sql`

**右键 → 新建 → 文本文档 → 重命名为 `建表脚本.sql` → 用记事本打开 → 粘贴以下内容：**

```sql
-- =============================================
-- 订单管理系统 - 数据库建表脚本
-- 适用：影刀RPA实施面试作品展示
-- =============================================

-- 1. 创建数据库
CREATE DATABASE IF NOT EXISTS order_system
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;

-- 2. 使用数据库
USE order_system;

-- 3. 创建客户表
DROP TABLE IF EXISTS customers;
CREATE TABLE customers (
  id INT AUTO_INCREMENT PRIMARY KEY COMMENT '客户ID',
  name VARCHAR(50) NOT NULL COMMENT '客户姓名',
  phone VARCHAR(20) COMMENT '联系电话',
  city VARCHAR(50) COMMENT '所在城市',
  level VARCHAR(10) DEFAULT '普通' COMMENT '客户等级：普通/黄金/钻石',
  register_date DATE DEFAULT (CURDATE()) COMMENT '注册日期',
  is_active TINYINT DEFAULT 1 COMMENT '是否活跃：1是/0否'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='客户表';

-- 4. 创建商品表
DROP TABLE IF EXISTS products;
CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY COMMENT '商品ID',
  name VARCHAR(100) NOT NULL COMMENT '商品名称',
  category VARCHAR(50) COMMENT '商品分类',
  price DECIMAL(10,2) NOT NULL COMMENT '单价',
  stock INT DEFAULT 0 COMMENT '库存数量',
  status VARCHAR(10) DEFAULT '上架' COMMENT '状态：上架/下架'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='商品表';

-- 5. 创建订单表
DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY COMMENT '订单ID',
  order_no VARCHAR(30) NOT NULL UNIQUE COMMENT '订单编号',
  customer_id INT NOT NULL COMMENT '客户ID',
  product_id INT NOT NULL COMMENT '商品ID',
  quantity INT NOT NULL DEFAULT 1 COMMENT '数量',
  unit_price DECIMAL(10,2) NOT NULL COMMENT '成交单价',
  total_amount DECIMAL(10,2) NOT NULL COMMENT '总金额',
  order_date DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '下单时间',
  status VARCHAR(10) DEFAULT '待发货' COMMENT '状态：待发货/已发货/已完成/已取消',
  INDEX idx_customer (customer_id),
  INDEX idx_product (product_id),
  INDEX idx_date (order_date),
  INDEX idx_status (status),
  FOREIGN KEY (customer_id) REFERENCES customers(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单表';
```

**保存文件**（`Ctrl+S`）。

### 第3步：执行建表脚本

**在HeidiSQL中：**
1. 文件 → 加载SQL文件 → 选择 `建表脚本.sql`
2. 或者直接复制SQL内容 → 粘贴到查询窗口
3. 按 `F9` 或点 **"执行"** 按钮

**在命令行中：**
```bash
mysql -u root -p < "E:\mystudy\影刀\作品集\02-订单管理系统\建表脚本.sql"
```

### 第4步：插入测试数据

新建 `测试数据.sql` → 粘贴以下内容：

```sql
-- =============================================
-- 订单管理系统 - 测试数据
-- =============================================
USE order_system;

-- 清空旧数据
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE products;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;

-- 插入客户
INSERT INTO customers (name, phone, city, level) VALUES
('张三', '13800138001', '北京', '钻石'),
('李四', '13912345678', '上海', '黄金'),
('王五', '15088889999', '广州', '普通'),
('赵六', '17766663333', '深圳', '黄金'),
('钱七', '15544442222', '北京', '普通');

-- 插入商品
INSERT INTO products (name, category, price, stock) VALUES
('iPhone 15 Pro', '手机', 8999.00, 50),
('MacBook Air M3', '电脑', 9999.00, 20),
('AirPods Pro 2', '配件', 1899.00, 100),
('华为Mate 60 Pro', '手机', 6999.00, 30),
('iPad Air', '平板', 4599.00, 40);

-- 插入订单
INSERT INTO orders (order_no, customer_id, product_id, quantity, unit_price, total_amount, order_date, status) VALUES
('ORD-20260501-001', 1, 1, 1, 8999.00, 8999.00, '2026-05-01 10:30:00', '已完成'),
('ORD-20260501-002', 2, 2, 1, 9999.00, 9999.00, '2026-05-01 14:20:00', '已完成'),
('ORD-20260501-003', 3, 3, 2, 1899.00, 3798.00, '2026-05-01 16:00:00', '已发货'),
('ORD-20260502-001', 1, 4, 1, 6999.00, 6999.00, '2026-05-02 09:15:00', '待发货'),
('ORD-20260502-002', 4, 5, 1, 4599.00, 4599.00, '2026-05-02 11:30:00', '待发货'),
('ORD-20260502-003', 5, 1, 1, 8999.00, 8999.00, '2026-05-02 15:45:00', '已取消'),
('ORD-20260503-001', 2, 3, 1, 1899.00, 1899.00, '2026-05-03 08:00:00', '待发货'),
('ORD-20260503-002', 3, 4, 2, 6999.00, 13998.00, '2026-05-03 10:30:00', '已完成'),
('ORD-20260504-001', 1, 2, 1, 9999.00, 9999.00, '2026-05-04 13:00:00', '已发货'),
('ORD-20260504-002', 4, 3, 1, 1899.00, 1899.00, '2026-05-04 17:20:00', '待发货');

-- 验证数据
SELECT '客户数：' AS 统计, COUNT(*) FROM customers
UNION ALL
SELECT '商品数：', COUNT(*) FROM products
UNION ALL
SELECT '订单数：', COUNT(*) FROM orders;
```

**执行方式同第3步。**

### 第5步：验证数据

在HeidiSQL查询窗口输入：

```sql
USE order_system;
SELECT * FROM customers;
SELECT * FROM products;
SELECT * FROM orders;
```

如果能看到10条订单数据，说明成功。

---

## 第二部分：影刀流程搭建（订单查询）

### 第6步：配置数据库连接

> 这是**第一次配置数据库连接**的操作。

1. 打开 **影刀**
2. 顶部菜单栏 → **"工具"** → **"数据库连接管理"**
3. 点 **"新建连接"**
4. 填写：
   - 连接名称：`订单系统_MySQL`
   - 类型：**MySQL**
   - 主机：`127.0.0.1`
   - 端口：`3306`
   - 数据库：`order_system`
   - 用户名：`root`
   - 密码：`root123`
5. 点 **"测试连接"** — 如果弹出"连接成功"说明配置正确
6. 点 **"保存"** → 关闭窗口

### 第7步：新建流程"查询昨日订单"

1. 影刀 → 左侧"流程" → **"新建流程"**
2. 名称：`订单查询_作品展示`
3. 点 **"确认"**

### 第8步：添加指令（按顺序）

**指令1：数据库查询 — 每日销售汇总**
> 搜索"数据库查询" → 拖入编辑区
> 连接名称：选择 `订单系统_MySQL`
> SQL语句：
```sql
SELECT
  o.order_no AS 订单号,
  c.name AS 客户,
  p.name AS 商品,
  o.quantity AS 数量,
  o.total_amount AS 金额,
  o.order_date AS 下单时间,
  o.status AS 状态
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id
WHERE DATE(o.order_date) = CURDATE()
ORDER BY o.order_date DESC;
```
> 查询结果存为变量：`today_orders`

**指令2：条件判断—是否有数据**
> 搜索"条件判断" → 拖入
> 条件：`today_orders.表格行数` `>` `0`

**指令3A：有数据 → 导出到Excel**
> 搜索"表格保存到Excel" → 拖到"是"分支下
> 表格对象：`today_orders`
> 文件路径：`E:\mystudy\影刀\作品集\02-订单管理系统\今日订单_{当前时间}.xlsx`

**指令3B：有数据 → 提示消息**
> 搜索"对话框-提示消息" → 拖到指令3A后面
> 标题：`查询成功`
> 内容：`今日有{today_orders.表格行数}条订单，已导出到文件`

**指令3C：无数据 → 提示消息**
> 拖到"否"分支下
> 标题：`无数据`
> 内容：`今日暂无新订单`

### 第9步：新建流程"销售统计报表"

1. 新建流程 → 名称 `销售统计报表_作品展示`

**指令1：数据库查询 — 分类销售统计**
```sql
SELECT
  p.category AS 商品分类,
  COUNT(o.id) AS 订单数,
  SUM(o.quantity) AS 总销量,
  SUM(o.total_amount) AS 总销售额,
  ROUND(AVG(o.total_amount), 2) AS 平均客单价
FROM orders o
JOIN products p ON o.product_id = p.id
WHERE o.status IN ('已完成', '已发货')
GROUP BY p.category
ORDER BY 总销售额 DESC;
```
> 结果存为变量：`category_stats`

**指令2：数据库查询 — 客户消费排行**
```sql
SELECT
  c.name AS 客户名称,
  c.level AS 等级,
  COUNT(o.id) AS 订单数,
  SUM(o.total_amount) AS 总消费额,
  MAX(o.order_date) AS 最近下单
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name, c.level
ORDER BY 总消费额 DESC;
```
> 结果存为变量：`customer_ranking`

**指令3：数据库查询 — 待发货订单**
```sql
SELECT
  o.order_no AS 订单号,
  c.name AS 客户,
  p.name AS 商品,
  o.quantity AS 数量,
  o.total_amount AS 金额
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id
WHERE o.status = '待发货'
ORDER BY o.order_date;
```
> 结果存为变量：`pending_orders`

**指令4：保存到Excel**
> 搜索"Excel-保存为"
> 文件路径：`E:\mystudy\影刀\作品集\02-订单管理系统\销售统计报表.xlsx`

**由于有多张表，可以用一个Excel多个Sheet的方式：**

**指令4：新建Excel**
> 搜索"新建Excel" → 拖入
> 文件路径：`E:\mystudy\影刀\作品集\02-订单管理系统\销售报表.xlsx`

**指令5：写入Sheet1（分类统计）**
> 搜索"写入表格到Excel" → 拖入
> 表格对象：`category_stats`
> 工作表：`商品分类统计`
> 起始单元格：`A1`

**指令6：写入Sheet2（客户排行）**
> 搜索"写入表格到Excel"
> 表格对象：`customer_ranking`
> 工作表：`客户消费排行`
> 起始单元格：`A1`

**指令7：写入Sheet3（待发货）**
> 搜索"写入表格到Excel"
> 表格对象：`pending_orders`
> 工作表：`待发货清单`
> 起始单元格：`A1`

**指令8：保存并关闭**
> 搜索"保存Excel" → 拖入
> 搜索"关闭Excel" → 拖入

**指令9：提示成功**
> 搜索"对话框-提示消息"
> 内容：`销售报表已生成！共{category_stats.表格行数}个分类、{customer_ranking.表格行数}个客户、{pending_orders.表格行数}个待发货订单`

---

## 第三部分：必会SQL语句（面试常考）

把这6条SQL记住，面试大概率问到：

```sql
-- 1. 多表联查（面试必问）
SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id;

-- 2. 分组统计
SELECT category, COUNT(*), SUM(price * quantity) FROM ...
GROUP BY category;

-- 3. 排序取前N
SELECT * FROM ... ORDER BY total_amount DESC LIMIT 5;

-- 4. 条件筛选
SELECT * FROM ... WHERE status = '待发货' AND order_date >= '2026-05-01';

-- 5. 更新数据
UPDATE orders SET status = '已发货' WHERE id = 1;

-- 6. 删除数据
DELETE FROM orders WHERE status = '已取消';
```

---

## 第四部分：简历写法

### 写法一（项目描述）

> **项目：MySQL订单管理系统**
>
> **技术栈：** MySQL + HeidiSQL + 影刀RPA
>
> **项目描述：** 独立设计并实现了面向电商场景的订单管理系统。使用MySQL完成客户表、商品表、订单表的三表设计，包含主外键约束、索引优化、自动增长等数据库特性。通过影刀数据库指令构建了订单查询、销售统计、待发货追踪等自动化流程。
>
> **我的职责：**
> - 独立完成数据库表结构设计（3张表，含字段类型、约束、索引）
> - 编写SQL脚本完成数据插入、更新、删除操作
> - 在影刀中搭建数据库连接和查询流程
> - 设计多Sheet报表自动生成功能
>
> **项目成果：**
> - 建表到报表生成：10分钟全自动
> - 支持多种维度的销售数据分析
> - 可直接用于客户现场的订单管理场景

### 写法二（技能点罗列）

```
✔ 熟练掌握MySQL：建库建表、CRUD、JOIN多表查询、GROUP BY聚合
✔ 熟悉数据库设计：主键外键、索引、字段类型选择、字符集设置
✔ 熟练使用HeidiSQL管理MySQL数据库
✔ 影刀数据库指令：连接配置、SQL执行、结果处理
```

---

## 📦 交付物清单

```
✅ 建表脚本.sql              ← 完整建表SQL（3张表）
✅ 测试数据.sql              ← 测试数据（5客户+5商品+10订单）
✅ 影刀流程×2               ← 订单查询 + 销售统计报表
✅ README.md                ← 本文档
```
