# FineEC-10

English | [简体中文](./README_zh.md)

## 📝 Description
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
