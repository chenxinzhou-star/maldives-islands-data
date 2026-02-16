# 🏝️ Maldives Islands Data | 马尔代夫岛屿数据库

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data Source](https://img.shields.io/badge/Source-yein.cn-green)](https://yein.cn)
[![Islands](https://img.shields.io/badge/Islands-185+-blue)]()

Open-source database of Maldives resort islands with detailed information for travel planning, research, and app development.

## 📊 Data Structure

Each island entry contains:

```json
{
  "id": 1,
  "name": "Soneva Fushi",
  "atoll": "Baa",
  "resort_type": "luxury",
  "price_range": { "min": 1500, "max": 5000, "currency": "USD" },
  "rating": 4.9,
  "features": ["private_pool", "beach_villa", "spa", "diving"],
  "best_for": ["honeymoon", "luxury", "families"],
  "transfer": { "type": "seaplane", "duration_minutes": 35 },
  "room_count": 65
}
```

## 🚀 Quick Start

### JavaScript/Node.js
```javascript
const islands = require('./islands.json');
const luxuryIslands = islands.islands.filter(i => i.resort_type === 'luxury');
console.log(luxuryIslands);
```

### Python
```python
import json

with open('islands.json') as f:
    data = json.load(f)
    
for island in data['islands']:
    print(f"{island['name']} - {island['atoll']} Atoll")
```

### cURL
```bash
curl https://raw.githubusercontent.com/chenxinzhou-star/maldives-islands-data/main/islands.json
```

## 📁 Files

| File | Description |
|------|-------------|
| `islands.json` | Main database (185+ islands) |
| `atolls.json` | Maldives atoll information |
| `features.json` | Feature definitions |

## 🔍 Use Cases

- **Travel Apps** - Build island comparison tools
- **Research** - Tourism and hospitality studies
- **Websites** - Travel planning content
- **Chatbots** - Travel recommendation engines

## 📊 Statistics

- **Total Islands**: 185+
- **Atolls Covered**: 20
- **Data Points per Island**: 12+
- **Last Updated**: 2026-02-16

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create your feature branch
3. Submit a pull request

## 📄 License

MIT License - Free for personal and commercial use.

## 🔗 Related

- [YEIN Maldives](https://yein.cn) - Maldives travel planning
- [Budget Calculator](https://github.com/chenxinzhou-star/maldives-budget-calculator)

---

**Data Source**: [YEIN 马尔代夫](https://yein.cn)

Made with ❤️ for Maldives travelers
