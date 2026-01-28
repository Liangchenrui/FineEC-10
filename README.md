# ECOMMERCE_CONFLICT Intent Dataset

[English](#english) | [简体中文](#chinese)

<a name="english"></a>

## 📝 Description (EN)
`FineEC-10` is an intent recognition dataset specifically designed for the e-commerce domain. The key feature of this dataset is the inclusion of several semantically similar and easily confused intents (e.g., `refund_query` vs. `return_item`). It is designed to challenge and evaluate models' performance in handling fine-grained intent conflicts.

### 📊 Statistics
- **Total Samples**: 500
- **Train Set**: 300
- **Test Set**: 200
- **Number of Classes**: 10
- **Distribution**: 50 samples per class (Perfectly Balanced)

### 🏷️ Labels
| Intent Label      | Description                       | Example                                    |
| :---------------- | :-------------------------------- | :----------------------------------------- |
| `account_access`  | Account login and access issues   | "I can't log into my account."             |
| `cancel_order`    | Cancel order requests             | "I want to cancel my last order."          |
| `delivery_delay`  | Inquire about shipping delays     | "Why is my package taking so long?"        |
| `order_tracking`  | Track shipment status             | "Where is my package?"                     |
| `payment_issue`   | Payment-related problems          | "My credit card was declined."             |
| `product_stock`   | Check item availability           | "Is this item still in stock?"             |
| `refund_query`    | Inquire about refunds             | "How do I get my money back?"              |
| `restock_request` | Request item restocking           | "When will you have more of this product?" |
| `return_item`     | Request item returns              | "I want to return this shirt."             |
| `security_alert`  | Security alerts/Account anomalies | "I saw a suspicious login on my account."  |

### 📂 Data Format
The data is stored in JSON Lines (JSONL) format. Each line contains `text` and `label` fields:
```json
{"text": "track my order", "label": "order_tracking"}
```

### 🚀 Quick Start
```python
import json

def load_data(file_path):
    data = []
    with open(file_path, 'r', encoding='utf-8') as f:
        for line in f:
            data.append(json.loads(line))
    return data

train_data = load_data('data/train.jsonl')
```

### ⚖️ License
This project is licensed under the [Apache License 2.0](LICENSE).

---

<a name="chinese"></a>

## 📝 简介 (CN)
`FineEC-10` 是一个专门为电商领域设计的意图识别数据集。该数据集的核心特点是包含了一系列语义高度相近、且在实际场景中极易混淆的意图（例如“退款咨询”与“退货请求”）。它旨在挑战和评估模型在处理细粒度意图冲突时的鲁棒性。

### 📊 数据统计
- **总样本数**: 500
- **训练集**: 300
- **测试集**: 200
- **类别数量**: 10
- **样本分布**: 每个类别 50 个样本（完全平衡）

### 🏷️ 类别定义
| 意图标签          | 描述               | 示例                                       |
| :---------------- | :----------------- | :----------------------------------------- |
| `account_access`  | 账户登录与访问问题 | "I can't log into my account."             |
| `cancel_order`    | 取消订单请求       | "I want to cancel my last order."          |
| `delivery_delay`  | 查询物流延迟       | "Why is my package taking so long?"        |
| `order_tracking`  | 订单物流追踪       | "Where is my package?"                     |
| `payment_issue`   | 支付相关问题       | "My credit card was declined."             |
| `product_stock`   | 查询库存情况       | "Is this item still in stock?"             |
| `refund_query`    | 退款咨询           | "How do I get my money back?"              |
| `restock_request` | 补货请求           | "When will you have more of this product?" |
| `return_item`     | 退货请求           | "I want to return this shirt."             |
| `security_alert`  | 安全警告/账户异常  | "I saw a suspicious login on my account."  |

### 📂 数据格式
数据采用 JSON Lines (JSONL) 格式存储，每行包含 `text` 和 `label` 两个字段：
```json
{"text": "track my order", "label": "order_tracking"}
```

### 🚀 快速开始
你可以使用 Python 的 `json` 模块轻松加载数据：
```python
import json

def load_data(file_path):
    data = []
    with open(file_path, 'r', encoding='utf-8') as f:
        for line in f:
            data.append(json.loads(line))
    return data

train_data = load_data('data/train.jsonl')
```

### ⚖️ 开源协议
本项目采用 [Apache License 2.0](LICENSE) 协议开源。
