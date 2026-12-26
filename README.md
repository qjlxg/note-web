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
  - **统一入口聚合**：整合 `text_tool.html`、`net_tool.html`、`url_tool.html`、`time_tool.html`、`diff_tool.html`、`bin_match_tool.html`、`unit_tool.html`、`kin_tool.html` 和 `iso.html` 等工具访问入口，支持切换新标签页或当前页打开。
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
  - **📦 批量提取**：独立模块，从杂乱或同行粘连的文本中提取网址，支持自动拆分粘连链接与无协议头补全 `https://`。
  - **🧹 网址去重**：独立模块，支持先拆分同行粘连网址再按行去重，以及忽略大小写去重。
  - **🗂️ 域名归类**：独立模块，按域名分组归类网址，支持归类前去重与按域名首字母排序，并保留结果继续处理、复制、导出 `.txt` 与批量打开链接。

### 4. 时间工具集（[time_tool.html](https://qjlxg.github.io/note-web/time_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/time_tool.html](https://qjlxg.github.io/note-web/time_tool.html)
- **核心功能**：
  - **万年历与节日倒计时**：显示今日公历日期、星期几、农历信息，自动提示距离最近节日/节气还有多少天，内置常见节日与 24 节气实时倒计时，并支持添加/删除本地自定义倒计时与分类筛选。
  - **万年历月历**：支持按月切换与回到今天，显示公历日期与中文农历日名（如初一、廿九等），并对周六/周日、法定放假/调休及节日/24 节气作醒目标注，点击日期可查看详情。
  - **日期间隔与推算**：计算两个日期相差天数/周数/约合月年数，以及基准日期加减天数推算目标日期与星期。
  - **周期计算与快捷时间格式**：按固定周期天数计算当前处于第几天及下一次节点，并提供标准时间、备份文件名戳、秒级时间戳、ISO 时间一键复制。

### 5. 单位与汇率换算（[unit_tool.html](https://qjlxg.github.io/note-web/unit_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/unit_tool.html](https://qjlxg.github.io/note-web/unit_tool.html)
- **核心功能**：
  - **长度换算（含市制）**：支持毫米、厘米、米、千米与市寸、市尺、市里以及英寸、英尺实时互转。
  - **重量换算（含市制）**：支持克、千克、吨与市斤、市两、市钱以及盎司、磅实时互转。
  - **体积与面积（含市亩）**：支持毫升、升、立方米与平方米、市亩、公顷换算，并附温度换算。
  - **实时人民币汇率换算**：支持自动拉取并缓存常见外币（USD、HKD、EUR、JPY、GBP、KRW）对人民币（CNY）实时汇率，支持手动刷新与自定义调整汇率。

### 6. 亲戚称呼计算器与速查（[kin_tool.html](https://qjlxg.github.io/note-web/kin_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/kin_tool.html](https://qjlxg.github.io/note-web/kin_tool.html)
- **核心功能**：
  - **🧩 关系链点选推算**：通过连点关系按钮（爸爸、妈妈、配偶、兄弟姐妹、子女等）实时推算“我应该称呼对方”与“对方应该称呼我”，支持回退一步与清空重算。
  - **📖 常见亲戚速查**：内置高频易混亲戚称呼卡片，支持按关键词或脉系（父系/堂亲、母系/表亲、姻亲/晚辈）筛选，点击卡片可直接带入关系链推算。

### 7. ISO 3166-1 国家与地区代码查询（[iso.html](https://qjlxg.github.io/note-web/iso.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/iso.html](https://qjlxg.github.io/note-web/iso.html)
- **核心功能**：
  - **实时检索筛选**：内置完整 249 笔 ISO 3166-1 国家/地区代码数据，支持按二位碼、三位碼、數字碼、中文名稱或英文名稱即時過濾。
  - **一键复制与列显示切换**：点击代碼或名稱即可複製，支援「複製組」快捷複製，並可隨時開關「數字碼」與「英文名」欄位顯示。

### 8. 文件内容差异对比（[diff_tool.html](https://qjlxg.github.io/note-web/diff_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/diff_tool.html](https://qjlxg.github.io/note-web/diff_tool.html)
- **核心功能**：
  - **双栏输入与文件拖入**：支持直接粘贴或拖入文本文件对比，可一键交换左右内容与清空。
  - **双视图与行内高亮**：支持并排对照视图与统一补丁视图，修改行支持字符级高亮与仅看差异折叠。
  - **规则过滤与导出**：支持忽略首尾空格、空行、大小写及 JSON 格式化排序后再比，提供增删/相似度统计、上一处/下一处跳转、复制 Diff 与导出 `.patch`。

### 9. 库位匹配回填（[bin_match_tool.html](https://qjlxg.github.io/note-web/bin_match_tool.html)）
- **访问路径**：[https://qjlxg.github.io/note-web/bin_match_tool.html](https://qjlxg.github.io/note-web/bin_match_tool.html)
- **核心功能**：
  - **双表导入与自动认列**：支持 CSV/TSV 拖入或直接粘贴，自动识别 `物料编码`、`仓库位置`、`仓库名称`、`库存状态` 等列。
  - **过滤与多库位合并**：支持按仓库名称、库存状态过滤，跳过空库位，并可选合并去重、带仓库合并或只取第一条。
  - **排查与导出**：支持预览仅看未匹配行、一键复制 TSV 粘贴到 WPS/Excel，以及导出带 UTF-8 BOM 的新 CSV（过滤默认留空不限，并支持保存偏好与填入表头模板）[cite: 7]。

---

## 仓库目录建议

```text
note-web/
├── README.md           # 仓库与工具说明
├── index.html          # 网页主入口
├── index_tools.html    # 工具箱总导航
├── text_tool.html      # 文本处理小工具
├── net_tool.html       # 网络与换算工具箱
├── url_tool.html       # 网址工具集
├── time_tool.html      # 时间工具集
├── diff_tool.html      # 文件内容差异对比
├── bin_match_tool.html # 库位匹配回填工具
├── unit_tool.html      # 单位与汇率换算
├── kin_tool.html       # 亲戚称呼计算器与速查
└── iso.html            # ISO 3166-1 国家与地区代码查询
