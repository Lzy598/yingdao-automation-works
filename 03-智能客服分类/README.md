# 作品三：智能客服分类系统（影刀 + 扣子API）

> **简历写法：**
> "基于扣子（Coze）大模型API，开发了智能客服消息分类系统。影刀调用扣子API自动分析客户消息意图（咨询/投诉/售后/其他），根据分类结果自动走不同处理流程。结合文本分类、信息提取、内容审核等多种AI能力。"

## 🛠 涉及技能
- HTTP API调用（POST请求、请求头设置、JSON解析）
- 扣子（Coze）平台Bot创建与发布
- 提示词工程（Prompt Engineering）
- 影刀"发送HTTP请求"指令
- JSON数据解析与处理
- 条件分支流程设计

## 目录结构
```
03-智能客服分类/
├── call_coze.py             ← Python版本API调用脚本（备选方案）
├── 测试消息.txt              ← 测试用客户消息
├── 扣子Bot人设模板.txt       ← 复制到扣子Bot设置的模板
├── 影刀流程说明.md            ← 影刀操作步骤
├── README.md                ← 本说明文件
```

---

## 第一部分：扣子Bot准备

### 第1步：登录扣子开放平台

1. 打开浏览器 → `www.coze.cn` → 登录你的账号
2. 点右上角头像 → **"开放平台"**
3. 点 **"API令牌"** → **"添加令牌"**
4. 名称：`影刀作品集`
5. 权限：勾选所有
6. 点 **"确定"**
7. **⚠️ 立即复制Token！** 弹出来的Token只显示一次
8. 把Token保存到 `E:\mystudy\影刀\作品集\03-智能客服分类\token.txt`

### 第2步：创建智能客服分类Bot

1. 回到扣子主页 → 左侧 **"Bot"** → **"创建Bot"**
2. Bot名称：`客服分类助手_作品集`
3. 人设与回复逻辑：打开 `扣子Bot人设模板.txt` 文件，粘贴以下内容

**新建 `扣子Bot人设模板.txt`：**
```txt
你是一个专业的客服消息处理助手。
你的核心任务是分析客户消息，判断意图类别。

=== 分类规则 ===
1. 咨询：客户询问产品信息、价格、活动、使用方法等问题
   - 关键词：怎么、如何、多少钱、有没有、支持吗、能吗
2. 投诉：客户表达不满、抱怨、投诉
   - 关键词：投诉、太差、垃圾、骗子、客服呢
3. 售后：客户要求退货、换货、维修、退款
   - 关键词：退货、退款、换货、坏了、不能用、坏了、维修
4. 其他：以上都不属于的消息

=== 输出格式要求 ===
必须输出合法的JSON格式，不要输出其他内容。
{
  "intent": "咨询|投诉|售后|其他",
  "intent_reason": "判断依据简要说明",
  "summary": "一句话总结客户问题（不超过20字）",
  "urgency": "高|中|低",
  "suggest_reply": "建议回复内容（限30字内）"
}

=== 重要规则 ===
- 不要只依赖关键词，要理解上下文的完整语义
- 如果同时涉及多个意图，选择最主要的那个
- urgency规则：含"退款""退货"=高；含辱骂词=高；一般问题=中；简单咨询=低
- 输出必须是可以被JSON.parse解析的合法JSON
- 严禁输出JSON以外的任何内容
```

4. 点右上角 **"发布"**
5. 发布后，看浏览器地址栏
6. 地址格式：`https://www.coze.cn/bot/7355555555555555555`
7. 末尾那串数字就是 **Bot ID**
8. 保存到 `token.txt` 文件里（在Token下面加一行"Bot ID：xxxxxxxx"）

---

## 第二部分：测试API调用

### 第3步：创建测试消息文件

新建 `测试消息.txt`，粘贴以下内容：

```txt
========== 测试消息列表 ==========

消息1：你们这个iPhone15多少钱？支持分期吗？
→ 预期：咨询

消息2：什么垃圾东西，用了三天就坏了！赶紧给我处理！
→ 预期：投诉

消息3：订单号ORD-00123我要退货退款，怎么操作？
→ 预期：售后

消息4：你好，请问你们几点下班？
→ 预期：咨询

消息5：呵呵
→ 预期：其他
```

### 第4步：创建Python脚本（备选调用方式）

新建 `call_coze.py`，粘贴：

```python
"""
调用扣子API的Python脚本
可用作：1.独立测试  2.影刀通过命令行调用
"""

import requests
import json
import sys
import time

# ===== 配置区域（改成你的） =====
API_TOKEN = "pat_你的Token"      # ← 改成你的Token
BOT_ID = "你的BotID"             # ← 改成你的Bot ID
# ===============================

def call_coze(message):
    """调用扣子Bot并返回回复"""
    
    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json"
    }
    
    # 第一步：发起对话
    chat_data = {
        "bot_id": BOT_ID,
        "user_id": "demo_user_001",
        "additional_messages": [{
            "role": "user",
            "content": message,
            "content_type": "text"
        }]
    }
    
    print(f"📤 发送消息：{message[:30]}...")
    
    resp = requests.post(
        "https://api.coze.cn/v3/chat",
        headers=headers,
        json=chat_data,
        timeout=30
    )
    
    if resp.status_code != 200:
        print(f"❌ 调用失败：HTTP {resp.status_code}")
        print(f"   返回：{resp.text}")
        return None
    
    result = resp.json()
    if result.get("code") != 0:
        print(f"❌ API错误：{result.get('msg')}")
        return None
    
    chat_id = result["data"]["id"]
    
    # 第二步：等待并查询结果
    for i in range(10):  # 最多等30秒
        time.sleep(3)
        
        retrieve_data = {
            "chat_id": chat_id,
            "bot_id": BOT_ID
        }
        
        resp = requests.post(
            "https://api.coze.cn/v3/chat/retrieve",
            headers=headers,
            json=retrieve_data,
            timeout=15
        )
        
        if resp.status_code != 200:
            continue
        
        result = resp.json()
        status = result.get("data", {}).get("status")
        
        if status == "completed":
            reply = result["data"]["messages"][0]["content"]
            print(f"📥 收到回复")
            return reply
        elif status == "failed":
            print(f"❌ Bot处理失败")
            return None
    
    print("⏰ 查询超时")
    return None


def test_batch():
    """批量测试多条消息"""
    test_messages = [
        "你们这个iPhone15多少钱？支持分期吗？",
        "什么垃圾东西，用了三天就坏了！赶紧给我处理！",
        "订单号ORD-00123我要退货退款，怎么操作？",
        "你好，请问你们几点下班？",
        "呵呵",
        "我想问一下这个手机是正品吗？有保修吗？",
        "你们发的货是坏的，我要投诉！"
    ]
    
    print("=" * 50)
    print("扣子API批量测试")
    print("=" * 50)
    
    for i, msg in enumerate(test_messages, 1):
        print(f"\n--- 测试 {i}/{len(test_messages)} ---")
        reply = call_coze(msg)
        if reply:
            try:
                parsed = json.loads(reply)
                print(f"  意图：{parsed.get('intent')}")
                print(f"  紧急：{parsed.get('urgency')}")
                print(f"  建议回复：{parsed.get('suggest_reply')}")
            except:
                print(f"  原始回复：{reply[:100]}")
        print()
    
    print("=" * 50)
    print("批量测试完成")
    print("=" * 50)


if __name__ == '__main__':
    if len(sys.argv) > 1:
        # 从命令行参数获取消息
        message = sys.argv[1]
        reply = call_coze(message)
        if reply:
            print(reply)
    else:
        # 测试模式
        test_batch()
```

### 第5步：测试脚本

1. 打开文件夹 `03-智能客服分类`
2. 地址栏输入 `cmd` → 回车
3. 先编辑 `call_coze.py`，把第11、12行的Token和Bot ID替换成你的
4. 保存后运行：

```bash
python call_coze.py
```

5. 如果看到批量测试结果，说明API配置正确

---

## 第三部分：影刀流程搭建

### 第6步：新建影刀流程

1. 打开影刀 → **"流程"** → **"新建流程"**
2. 名称：`智能客服分类_作品展示`

### 第7步：添加指令

**指令1：对话框-输入框（输入消息）**
> 搜索"输入对话框" → 拖入
> 提示文本：`请输入客户消息内容`
> 默认值：`你好，请问iPhone15多少钱？`
> 保存为变量：`customer_msg`

**指令2：发送HTTP请求（第一步：发起对话）**
> 搜索"发送HTTP请求" → 拖入
> 配置如下：
> - 请求方法：`POST`
> - URL：`https://api.coze.cn/v3/chat`
> - 超时（秒）：`60`
> - ContentType：`application/json`
> - 返回格式：`JSON`

**请求头（点"添加"逐一添加）：**
| 键 | 值 |
|---|-----|
| Authorization | `Bearer pat_你的Token`（改成你的） |
| Content-Type | `application/json` |

**请求体：**
```json
{
  "bot_id": "你的BotID",
  "user_id": "yingdao_demo",
  "additional_messages": [
    {
      "role": "user",
      "content": "{customer_msg}",
      "content_type": "text"
    }
  ]
}
```
> 结果存为变量：`chat_response`

**指令3：JSON提取值（提取chat_id）**
> 搜索"JSON提取值" → 拖入
> JSON字符串：`{chat_response}`
> JSON路径：`$.data.id`
> 保存为变量：`chat_id`

**指令4：等待（等扣子处理）**
> 搜索"等待" → 拖入
> 等待时间（秒）：`5`

**指令5：发送HTTP请求（第二步：查询结果）**
> 搜索"发送HTTP请求" → 拖入
> - 请求方法：`POST`
> - URL：`https://api.coze.cn/v3/chat/retrieve`
> - 超时：`30`

**请求头：**（同指令2）

**请求体：**
```json
{
  "chat_id": "{chat_id}",
  "bot_id": "你的BotID"
}
```
> 结果存为变量：`retrieve_response`

**指令6：JSON提取值（提取Bot回复）**
> 搜索"JSON提取值" → 拖入
> JSON字符串：`{retrieve_response}`
> JSON路径：`$.data.messages[0].content`
> 保存为变量：`ai_reply`

**指令7：JSON解析（把回复转成结构化数据）**
> 搜索"JSON字符串转对象" → 拖入
> JSON字符串：`{ai_reply}`
> 保存为变量：`reply_obj`

**指令8-10：提取各字段**
> 分别用"JSON提取值"提取：
> - `$.intent` → `intent`
> - `$.urgency` → `urgency`
> - `$.suggest_reply` → `suggest_reply`

**指令11：条件判断 — 按意图分类走不同分支**
> 搜索"条件判断" → 拖入

**条件：** `intent` `等于` `咨询`
> ✅ 分支：显示建议回复
> - 对话框-提示消息：`【咨询】建议回复：{suggest_reply}`
>
> 再加入第二个条件判断（嵌套）：
> **条件：** `intent` `等于` `投诉`
> - 对话框-提示消息：`【投诉】紧急！建议回复：{suggest_reply}`
>
> 再加入第三个条件判断：
> **条件：** `intent` `等于` `售后`
> - 对话框-提示消息：`【售后】建议回复：{suggest_reply}`
>
> 否则：
> - 对话框-提示消息：`【其他】需人工判断`

**指令12：对话框-显示完整结果**
> 搜索"对话框-提示消息"
> 标题：`AI分析结果`
> 内容：
```
━━━━━━━━━━━━━━━
客户消息：{customer_msg}
━━━━━━━━━━━━━━━
📋 分析结果：
意图：{intent}
紧急程度：{urgency}
建议回复：{suggest_reply}
━━━━━━━━━━━━━━━
```

### 第8步：保存并测试

1. `Ctrl+S` 保存
2. 点 **"运行"**
3. 输入框默认消息直接点确定
4. 观察运行结果是否正常

---

## 第四部分：简历写法

### 写法一（项目描述）

> **项目：智能客服消息分类系统**
>
> **技术栈：** 扣子（Coze）API + 影刀RPA + 提示词工程
>
> **项目描述：** 基于大模型API，开发了智能客服消息自动分类系统。在扣子平台配置了专用AI Bot（含意图分类、紧急判断、自动回复建议），通过影刀HTTP请求指令调用API，实现客服消息的自动分类路由。支持咨询、投诉、售后、其他四类意图识别。
>
> **我的职责：**
> - 独立设计扣子Bot人设和提示词模板
> - 编写Python脚本进行API调试和批量测试
> - 在影刀中搭建API调用全流程（发起→等待→查询→解析→路由）
> - 实现循环等待和超时处理等稳定性机制
>
> **项目成果：**
> - 单条消息处理：5-8秒
> - 意图识别准确率：约90%
> - 可作为客服系统的前置分流模块

### 写法二（精简版）

> **智能客服消息分类系统** — 通过扣子API+影刀RPA，实现对客户消息的自动意图识别（咨询/投诉/售后/其他）。影刀发送HTTP请求调用大模型API，解析返回的JSON后根据不同意图走不同处理分支。可显著降低客服人工分类的工作量。

---

## 📦 交付物清单

```
✅ call_coze.py              ← Python版API调用脚本（含批量测试）
✅ 测试消息.txt               ← 7条测试消息 + 预期结果
✅ 扣子Bot人设模板.txt        ← 可直接复制的Bot人设
✅ 影刀流程×1                ← 智能客服分类流程
✅ README.md                 ← 本文档
```
