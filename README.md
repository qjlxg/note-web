# Note-Web 公开网页壳与纯前端小工具集

本仓库（`qjlxg/note-web`）托管纯前端单页网页与轻量实用工具，通过 **GitHub Pages** 直接访问，不依赖后端服务器，也不在公开代码中存放个人凭证或私有数据。

- **在线访问入口**：[Note-Web 主页](https://qjlxg.github.io/note-web/)
- **工具箱总导航**：[打开 index_tools.html](https://qjlxg.github.io/note-web/index_tools.html)
- **关联私有仓库**：`qjlxg/my-notes`（用于存放笔记主文件、`backup/` 历史快照及 `.meta.json` 配置）

---

## 内置小工具一览

### 0. 工具箱总导航（[index_tools.html](https://qjlxg.github.io/note-web/index_tools.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/index_tools.html](https://qjlxg.github.io/note-web/index_tools.html)
- **核心功能**：
  - **统一入口聚合**：整合 `text_tool.html`、`net_tool.html`、`url_tool.html` 和 `time_tool.html` 的访问入口，支持切换新标签页或当前页打开。
  - **检索与收藏**：支持按关键词实时搜索、按分类筛选，以及本地收藏常用小工具和切换日间/夜间模式。

### 1. 文本处理小工具（[text_tool.html](https://qjlxg.github.io/note-web/text_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/text_tool.html](https://qjlxg.github.io/note-web/text_tool.html)
- **核心功能**：
  - **JSON 格式化 / 压缩**：支持 2/4 空格缩进、单行压缩、键名排序。
  - **按行去重（含粘连拆分）**：支持全局去重、仅去除连续重复行、忽略首尾空格/空行/大小写、统计重复次数，以及行内自拼接重复拆分、常见分隔符拆行、指定前导词自动换行。
  - **提取关键词**：支持提取包含关键词的整行、仅提取匹配词条、无关键词时自动统计高频词。
  - **文本整理**：支持行排序/反转/随机打乱、大小写转换、去空行/去首尾空格、添加行号与前后缀、自定义合并分隔符，支持结果继续送入输入区或导出文件。

### 2. 网络与换算工具箱（[net_tool.html](https://qjlxg.github.io/note-web/net_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/net_tool.html](https://qjlxg.github.io/note-web/net_tool.html)
- **核心功能**：
  - **公网 IP 与 IP 归属查询**：自动获取当前出口公网 IP，并支持查询指定 IPv4 / IPv6 地址的国家、省市/区域与运营商（多源兜底）。
  - **DNS 记录查询**：通过 DoH 查询域名的 `A`、`CNAME`、`MX`、`TXT`、`AAAA` 记录及 TTL。
  - **子网划分**：计算 IPv4 / IPv6 CIDR 网段、子网掩码、网络地址、广播地址、可用主机范围、可用主机数及按需拆分子网。
  - **常用换算**：支持 IPv4 点分十进制与十进制整数/十六进制/32 位二进制互转、存储容量（1000/1024 进制）与带宽速率换算、2/8/10/16 进制互转、Unix 时间戳与日期时间互转。

### 3. 网址工具集（[url_tool.html](https://qjlxg.github.io/note-web/url_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/url_tool.html](https://qjlxg.github.io/note-web/url_tool.html)
- **核心功能**：
  - **编码 / 解码**：支持智能解码还原百分号编码/中文参数，以及 `encodeURIComponent` / `encodeURI` 编码。
  - **参数解析与清理**：拆解协议、域名、路径、查询参数与锚点，支持一键剔除常见追踪参数（如 `utm_*`、`spm`、`fbclid`、`gclid`、`from`）或自定义移除参数名。
  - **批量提取 / 去重 / 归类**：从杂乱或同行粘连的文本中提取网址并去重，支持无协议头补全 `https://`、按域名排序、按域名分组归类，以及批量打开或导出 `.txt`。

### 4. 时间工具集（[time_tool.html](https://qjlxg.github.io/note-web/time_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/time_tool.html](https://qjlxg.github.io/note-web/time_tool.html)
- **核心功能**：
  - **万年历与节日倒计时**：显示今日公历日期、星期几、农历信息，自动提示距离最近节日/节气还有多少天，内置常见节日与 24 节气实时倒计时，并支持添加/删除本地自定义倒计时与分类筛选。
  - **日期间隔与推算**：计算两个日期相差天数/周数/约合月年数，以及基准日期加减天数推算目标日期与星期。
  - **时间戳与日期互转**：支持 10 位秒级、13 位毫秒级时间戳与本地/UTC 时间互相转换。
  - **周期计算与快捷时间格式**：按固定周期天数计算当前处于第几天及下一次节点，并提供标准时间、备份文件名戳、秒级时间戳、ISO 时间一键复制。

---

## 仓库目录建议

```text
note-web/
├── README.md         # 仓库与工具说明
├── index.html        # 网页主入口
├── index_tools.html  # 工具箱总导航
├── text_tool.html    # 文本处理小工具
├── net_tool.html     # 网络与换算工具箱
├── url_tool.html     # 网址工具集
└── time_tool.html    # 时间工具集
