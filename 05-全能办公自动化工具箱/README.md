# 作品五：全能办公自动化工具箱

> **简历写法：**
> "设计并实现了一套全能办公自动化工具箱，集成数据清洗（Python+影刀）、数据库操作（MySQL）、AI分析（扣子API）、批量处理等核心功能。用一个主控界面统一控制，展示了Python脚本、数据库操作、API调用在企业自动化场景中的综合应用能力。"

## 🛠 涉及技能
- Python脚本开发（pandas、requests）
- MySQL数据库操作
- HTTP API调用（扣子/大模型）
- 影刀RPA流程编排
- 子流程封装与调用
- 综合方案设计能力

## 目录结构
```
05-全能办公自动化工具箱/
├── scripts/                 ← Python脚本目录
│   ├── data_cleaner.py     ← 数据清洗脚本
│   ├── db_helper.py        ← 数据库辅助脚本
│   └── api_helper.py       ← API调用脚本
├── 影刀主控流程说明.md       ← 主控流程搭建步骤
├── README.md               ← 本文档
```

---

## 第一部分：Python脚本库

### 第1步：创建脚本目录

在 `05-全能办公自动化工具箱` 里新建文件夹 `scripts`

### 第2步：数据库辅助脚本

新建 `scripts\db_helper.py`，粘贴：

```python
"""
数据库辅助工具
功能：通过命令行执行SQL并导出结果
"""

import pymysql
import csv
import sys
import os
from datetime import datetime


def connect_db():
    """连接MySQL数据库"""
    return pymysql.connect(
        host='127.0.0.1',
        port=3306,
        user='root',
        password='root123',
        database='order_system',
        charset='utf8mb4'
    )


def execute_query(sql, output_file=None):
    """执行查询SQL并输出到CSV"""
    conn = connect_db()
    cursor = conn.cursor()
    
    try:
        cursor.execute(sql)
        columns = [desc[0] for desc in cursor.description]
        rows = cursor.fetchall()
        
        print(f"📊 查询结果：{len(rows)} 行")
        
        if output_file:
            with open(output_file, 'w', encoding='utf-8-sig', newline='') as f:
                writer = csv.writer(f)
                writer.writerow(columns)
                writer.writerows(rows)
            print(f"💾 已导出：{output_file}")
        
        # 打印前5行预览
        print(f"\n📋 列名：{columns}")
        for i, row in enumerate(rows[:5], 1):
            print(f"   {i}. {row}")
        if len(rows) > 5:
            print(f"   ... 还有 {len(rows)-5} 行")
        
        return columns, rows
    
    except Exception as e:
        print(f"❌ 查询失败：{e}")
        return None, None
    finally:
        cursor.close()
        conn.close()


def execute_update(sql):
    """执行更新SQL（INSERT/UPDATE/DELETE）"""
    conn = connect_db()
    cursor = conn.cursor()
    
    try:
        affected = cursor.execute(sql)
        conn.commit()
        print(f"✅ 执行成功，影响 {affected} 行")
        return affected
    except Exception as e:
        conn.rollback()
        print(f"❌ 执行失败：{e}")
        return -1
    finally:
        cursor.close()
        conn.close()


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("数据库辅助工具")
        print("用法：")
        print("  查询：python db_helper.py query \"SQL语句\" [输出.csv]")
        print("  更新：python db_helper.py update \"SQL语句\"")
        sys.exit(1)
    
    action = sys.argv[1].lower()
    
    if action == 'query' and len(sys.argv) >= 3:
        sql = sys.argv[2]
        output = sys.argv[3] if len(sys.argv) > 3 else None
        execute_query(sql, output)
    elif action == 'update' and len(sys.argv) == 3:
        sql = sys.argv[2]
        execute_update(sql)
    else:
        print("参数错误！")
```

### 第3步：API调用脚本

新建 `scripts\api_helper.py`，粘贴：

```python
"""
API调用辅助工具
功能：通过命令行调用扣子API
"""

import requests
import json
import sys
import time

# 配置（改成你的）
API_TOKEN = "pat_你的Token"
BOT_ID = "你的BotID"


def call_coze(message):
    """调用扣子Bot"""
    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json"
    }
    
    # 发起对话
    resp = requests.post(
        "https://api.coze.cn/v3/chat",
        headers=headers,
        json={
            "bot_id": BOT_ID,
            "user_id": "toolbox_user",
            "additional_messages": [{
                "role": "user",
                "content": message,
                "content_type": "text"
            }]
        },
        timeout=30
    )
    
    if resp.status_code != 200:
        return json.dumps({"error": f"HTTP {resp.status_code}"})
    
    result = resp.json()
    if result.get("code") != 0:
        return json.dumps({"error": result.get("msg")})
    
    chat_id = result["data"]["id"]
    
    # 查询结果
    for i in range(10):
        time.sleep(3)
        resp = requests.post(
            "https://api.coze.cn/v3/chat/retrieve",
            headers=headers,
            json={"chat_id": chat_id, "bot_id": BOT_ID},
            timeout=15
        )
        
        if resp.status_code != 200:
            continue
        
        result = resp.json()
        if result.get("data", {}).get("status") == "completed":
            return result["data"]["messages"][0]["content"]
    
    return json.dumps({"error": "timeout"})


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("API调用工具")
        print("用法：")
        print('  python api_helper.py "你好"')
        sys.exit(1)
    
    message = sys.argv[1]
    result = call_coze(message)
    print(result)
```

### 第4步：一键运行脚本

新建 `scripts\run_all.py`，粘贴：

```python
"""
工具箱一键运行脚本
自动执行：数据清洗→数据库查询→API调用

用法：python run_all.py
"""

import subprocess
import sys
import os

# 获取当前脚本所在目录
SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))

def run_step(step_name, command):
    """执行一个步骤并打印结果"""
    print(f"\n{'='*50}")
    print(f"🔧 步骤：{step_name}")
    print(f"💻 命令：{command}")
    print(f"{'='*50}")
    
    result = subprocess.run(command, shell=True, capture_output=True, text=True)
    
    if result.stdout:
        print(result.stdout)
    if result.stderr:
        print(f"⚠️ 错误：{result.stderr}")
    
    success = result.returncode == 0
    print(f"{'✅ 成功' if success else '❌ 失败'}")
    return success


def main():
    print(f"""
╔══════════════════════════════════════╗
║    全能办公自动化工具箱                ║
║    按顺序执行：数据清洗→数据库查询→API  ║
╚══════════════════════════════════════╝
""")
    
    results = []
    
    # 步骤1：准备测试数据文件
    test_dir = os.path.join(SCRIPT_DIR, "..", "test_data")
    os.makedirs(test_dir, exist_ok=True)
    
    # 步骤2：数据清洗
    input_file = os.path.join(SCRIPT_DIR, "..", "..", "01-数据清洗工具", "测试数据.xlsx")
    output_file = os.path.join(test_dir, "已清洗_测试数据.xlsx")
    
    cmd1 = f'python "{os.path.join(SCRIPT_DIR, "..", "..", "01-数据清洗工具", "data_cleaner.py")}" "{input_file}" "{output_file}"'
    results.append(run_step("数据清洗", cmd1))
    
    # 步骤3：数据库查询
    cmd2 = f'python "{os.path.join(SCRIPT_DIR, "db_helper.py")}" query "SELECT COUNT(*) AS 订单总数, SUM(total_amount) AS 总销售额 FROM order_system.orders"'
    results.append(run_step("数据库查询（订单统计）", cmd2))
    
    cmd3 = f'python "{os.path.join(SCRIPT_DIR, "db_helper.py")}" query "SELECT c.name, COUNT(o.id) AS 订单数 FROM order_system.customers c LEFT JOIN order_system.orders o ON c.id=o.customer_id GROUP BY c.id, c.name ORDER BY 订单数 DESC"'
    results.append(run_step("数据库查询（客户排行）", cmd3))
    
    # 步骤4：API调用（扣子）
    msg = "请用一句话总结今天的运营情况：数据清洗8行→5行，数据库查到10条订单，一切正常。"
    cmd4 = f'python "{os.path.join(SCRIPT_DIR, "api_helper.py")}" "{msg}"'
    results.append(run_step("AI分析（扣子API调用）", cmd4))
    
    # 汇总
    print(f"\n{'='*50}")
    print("📊 执行汇总")
    print(f"{'='*50}")
    success_count = sum(1 for r in results if r)
    fail_count = sum(1 for r in results if not r)
    total = len(results)
    print(f"总计 {total} 个步骤，✅ {success_count} 个成功，❌ {fail_count} 个失败")
    print(f"成功率：{success_count/total*100:.0f}%")


if __name__ == '__main__':
    main()
```

### 第5步：安装Python依赖

在 `scripts` 文件夹里打开命令行，运行：

```bash
pip install pymysql pandas requests openpyxl
```

---

## 第二部分：影刀主控流程

### 第6步：创建主控流程

1. 打开影刀 → **新建流程**
2. 名称：`全能工具箱_主控台`

### 第7步：创建选择界面

**指令1：对话框-选择列表**
> 搜索"下拉列表对话框"或"选择对话框" → 拖入
> 标题：`全能办公自动化工具箱`
> 提示文本：`请选择要执行的功能`
> 选项列表：
```
📊 1. 数据清洗（清洗Excel数据）
🗄️ 2. 数据库查询（查询订单系统）
🤖 3. AI分析（调用扣子API）
🔄 4. 一键运行（全部执行）
```
> 保存为变量：`selected_option`

### 第8步：条件分支处理各功能

**指令2：条件判断 → 根据选择执行不同功能**
> 条件：`selected_option` 包含 `1`

**分支A：数据清洗**
> - 对话框-输入框：请输入Excel路径 → 默认值用作品一的测试文件
> - 执行命令行：
>   命令：`python E:\mystudy\影刀\作品集\01-数据清洗工具\data_cleaner.py "{输入路径}"`
>   等待完成：是
> - 提示消息显示结果

**分支B：数据库查询（条件包含"2"）**
> - 对话框-输入框：
>   提示：请输入SQL查询语句
>   默认值：`SELECT * FROM order_system.orders LIMIT 5`
> - 执行命令行：
>   命令：`python E:\mystudy\影刀\作品集\05-全能办公自动化工具箱\scripts\db_helper.py query "{SQL语句}"`
>   等待完成：是
> - 提示消息显示结果

**分支C：AI分析（条件包含"3"）**
> - 对话框-输入框：
>   提示：请输入要分析的内容
>   默认值：`请判断以下评论的情感：这个产品质量太差了`
> - 执行命令行：
>   命令：`python E:\mystudy\影刀\作品集\05-全能办公自动化工具箱\scripts\api_helper.py "{内容}"`
> - 提示消息显示结果

**分支D：一键运行（条件包含"4"）**
> - 对话框-提示消息：
>   内容：即将按顺序执行：数据清洗→数据库查询→AI分析，是否继续？
>   按钮：是/否
> - 如果"是"：
>   执行命令行：`python E:\mystudy\影刀\作品集\05-全能办公自动化工具箱\scripts\run_all.py`
> - 提示消息显示汇总结果

### 第9步：添加循环（可多次执行）

**包一个循环在外面：**

搜索"无限循环" → 拖到最外面
> 把步骤1~8全部包在循环里
> 在选项里加一项：`🚪 0. 退出`
> 如果选中"0. 退出" → 跳出循环

### 第10步：保存并测试

1. `Ctrl+S` 保存
2. 点 **"运行"**
3. 应该看到选择界面
4. 选一个功能测试

---

## 第三部分：简历写法

### 写法一（详细版）

> **项目：全能办公自动化工具箱**
>
> **技术栈：** Python + MySQL + 扣子API + 影刀RPA
>
> **项目描述：** 集成Python脚本、MySQL数据库操作、大模型API调用三大能力的综合自动化工具箱。采用统一主控界面设计，用户可通过影刀一键选择执行数据清洗、数据库查询、AI分析等功能。"一键运行"模式可串联全部功能，展示从数据获取→清洗→分析→汇总的完整自动化流水线。
>
> **我的职责：**
> - 编写3个核心Python脚本（数据库辅助、API调用、总控调度）
> - 在影刀中搭建主控界面（选择列表 + 条件分支 + 循环）
> - 整合前4个作品的核心功能
> - 编写一键运行脚本
>
> **项目成果：**
> - 1个主控界面 + 3个Python脚本 + 3种核心能力
> - 体现了"从基础到综合"的技术成长路径
> - 展示了对RPA+Python+SQL+API的全栈掌握

### 写法二（面试说辞）

面试时可以这样说：

> "这个作品把我前面4个作品的能力整合到了一起，做了一个一站式的工具箱。
>
> 你打开影刀运行这个流程，会看到一个选择界面，有4个选项：
> 1. 数据清洗 — 调用我之前做的Python清洗脚本
> 2. 数据库查询 — 连MySQL，可以输入任意SQL语句查询
> 3. AI分析 — 调用扣子大模型API，文本分类、信息提取都能做
> 4. 一键运行 — 全部功能串起来跑一遍
>
> 选择4的话，它会先清洗测试数据，然后查数据库拿到订单统计，最后调扣子API生成一个运营总结。整个过程也就30秒。
>
> 这个作品的价值在于展示了我的综合能力：不是只会一个工具，而是能把Python、数据库、API、RPA串起来，搭建一个完整的自动化解决方案。"

---

## 第四部分：GitHub上传

见 `00-GitHub教程` 文件夹的 `GitHub使用教程.md`

---

## 📦 交付物清单

```
✅ scripts/
   ├── db_helper.py          ← 数据库辅助（查询/更新/导出）
   ├── api_helper.py         ← 扣子API调用
   └── run_all.py            ← 一键运行总控
✅ 影刀主控流程×1            ← 全能工具箱主控台
✅ README.md                ← 本文档
```
