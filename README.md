# Wiki to KB

将 MediaWiki 站点（.wiki.gg、fandom.com、自建 Wiki）爬取为知识库 JSON 文件。

## 特性

- 通过 MediaWiki API 爬取，无需浏览器
- 自动去除 HTML 和 Wiki markup，提取纯文本
- 从标题和内容自动生成关键词
- 支持分页、命名空间过滤、模板跳过
- 纯 Python 标准库，无第三方依赖

## 安装

```bash
git clone https://github.com/yourname/wiki-to-kb.git
cd wiki-to-kb
```

无需安装依赖，仅使用 Python 标准库。

## 使用

```bash
# 基本用法
python wiki_to_kb.py https://biomesoplenty.wiki.gg biomesoplenty.json

# 限制爬取数量
python wiki_to_kb.py https://some-mod.wiki.gg output.json --limit 50

# 自定义选项
python wiki_to_kb.py https://some-mod.wiki.gg output.json \
    --namespace 0 \
    --min-length 200 \
    --delay 0.5 \
    --skip-template
```

### 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `base_url` | (必填) | Wiki 基础 URL |
| `output` | (必填) | 输出 JSON 文件路径 |
| `--limit` | 0 (全部) | 最大处理页面数 |
| `--namespace` | 0 | 命名空间 (0 = 文章) |
| `--min-length` | 200 | 最小内容长度 |
| `--delay` | 0.5 | API 请求间隔 (秒) |
| `--skip-template` | True | 跳过子页面/模板 |
| `--no-skip-template` | - | 包含子页面/模板 |

## 输出格式

```json
[
  {
    "title": "Diamond Sword",
    "keywords": ["diamond", "sword", "weapon"],
    "summary": "The diamond sword is a weapon...",
    "content": "Full page content here..."
  }
]
```

## 许可证

MIT
