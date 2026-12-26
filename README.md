<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Note-Web 工具箱总导航</title>
    <style>
        :root {
            --bg-color: #f4f5f7;
            --panel-bg: #ffffff;
            --sub-bg: #fafbfc;
            --hover-bg: #f0f3f6;
            --active-bg: #ddf4ff;
            --text-main: #1f2328;
            --text-muted: #656d76;
            --border-color: #d0d7de;
            --border-soft: #e6ebf0;
            --primary-color: #0969da;
            --primary-hover: #0550ae;
            --success-color: #1a7f37;
            --star-color: #bf8700;
        }

        body.dark {
            --bg-color: #0d1117;
            --panel-bg: #161b22;
            --sub-bg: #0d1117;
            --hover-bg: #21262d;
            --active-bg: #1f3a5f;
            --text-main: #e6edf3;
            --text-muted: #8b949e;
            --border-color: #30363d;
            --border-soft: #21262d;
            --primary-color: #2f81f7;
            --primary-hover: #1f6feb;
            --success-color: #3fb950;
            --star-color: #d29922;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
            background: var(--bg-color);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        header {
            background: var(--panel-bg);
            border-bottom: 1px solid var(--border-color);
            padding: 12px 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            flex-wrap: wrap;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .brand h1 {
            font-size: 16px;
            font-weight: 700;
        }

        .badge {
            font-size: 12px;
            padding: 2px 8px;
            border-radius: 12px;
            background: rgba(26, 127, 55, 0.14);
            color: var(--success-color);
            font-weight: 500;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        button,
        a.btn-link {
            padding: 6px 12px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            background: var(--hover-bg);
            color: var(--text-main);
            font-size: 12px;
            cursor: pointer;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            transition: all 0.15s;
        }

        button:hover,
        a.btn-link:hover {
            background: var(--active-bg);
        }

        button.primary,
        a.btn-primary {
            background: var(--primary-color);
            color: #ffffff;
            border-color: var(--primary-color);
            font-weight: 600;
        }

        button.primary:hover,
        a.btn-primary:hover {
            background: var(--primary-hover);
        }

        button.active-filter {
            background: var(--primary-color);
            color: #ffffff;
            border-color: var(--primary-color);
            font-weight: 600;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 14px;
            flex: 1;
        }

        .filter-bar {
            background: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
        }

        .filter-group {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        input[type="search"] {
            padding: 6px 10px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            background: var(--sub-bg);
            color: var(--text-main);
            font-size: 13px;
            min-width: 220px;
            outline: none;
        }

        input[type="search"]:focus {
            border-color: var(--primary-color);
        }

        .tool-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
            gap: 14px;
        }

        .tool-card {
            background: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 14px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 12px;
        }

        .tool-top {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .tool-head {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }

        .tool-title {
            font-size: 15px;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .star-btn {
            padding: 3px 7px;
            font-size: 12px;
        }

        .star-btn.starred {
            color: var(--star-color);
            border-color: var(--star-color);
        }

        .tool-file {
            font-size: 12px;
            color: var(--text-muted);
            font-family: Consolas, Monaco, "SFMono-Regular", "PingFang SC", "Microsoft YaHei", monospace;
        }

        .tool-desc {
            font-size: 13px;
            color: var(--text-muted);
            line-height: 1.55;
        }

        .tool-tags {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        .tag {
            font-size: 11px;
            padding: 2px 7px;
            border-radius: 10px;
            background: var(--sub-bg);
            border: 1px solid var(--border-soft);
            color: var(--text-muted);
        }

        .tool-foot {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            padding-top: 8px;
            border-top: 1px solid var(--border-soft);
        }

        .empty-tip {
            background: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 24px;
            text-align: center;
            color: var(--text-muted);
            font-size: 13px;
        }

        footer {
            text-align: center;
            padding: 12px 16px;
            font-size: 12px;
            color: var(--text-muted);
        }

        @media (max-width: 600px) {
            input[type="search"] {
                width: 100%;
                min-width: 0;
            }
        }
    </style>
</head>
<body>

<header>
    <div class="brand">
        <h1>🧰 Note-Web 工具箱总导航</h1>
        <span class="badge">纯前端单页集合</span>
    </div>
    <div class="header-actions">
        <a class="btn-link" href="./index.html" target="_blank" rel="noopener noreferrer">📓 笔记本主页</a>
        <button onclick="toggleOpenMode()" id="openModeBtn">🗗 新标签打开</button>
        <button onclick="toggleTheme()" id="themeBtn">🌙 夜间</button>
    </div>
</header>

<main class="container">
    <section class="filter-bar">
        <div class="filter-group">
            <button id="fltAll" class="active-filter" onclick="setCategory('all')">全部工具 (6)</button>
            <button id="fltFav" onclick="setCategory('fav')">⭐ 已收藏</button>
            <button id="fltText" onclick="setCategory('text')">文本/数据</button>
            <button id="fltNet" onclick="setCategory('net')">网络/换算</button>
            <button id="fltTime" onclick="setCategory('time')">时间/日历</button>
        </div>
        <div class="filter-group">
            <input type="search" id="searchInput" placeholder="搜索工具名称或功能，如 JSON、DNS、农历..." oninput="renderTools()">
        </div>
    </section>

    <section id="toolGrid" class="tool-grid"></section>
    <div id="emptyTip" class="empty-tip" style="display: none;">没有匹配的小工具，试试清空搜索词或切换分类。</div>
</main>

<footer>
    托管于 GitHub Pages · 各工具均为独立单文件 HTML，数据与偏好优先保存在本地浏览器中
</footer>

<script>
    const THEME_KEY = 'gh_tools_hub_theme_v1';
    const FAV_KEY = 'gh_tools_hub_favs_v1';
    const OPEN_MODE_KEY = 'gh_tools_hub_open_blank_v1';

    const TOOLS = [
        {
            id: 'text_tool',
            icon: '📝',
            name: '文本处理小工具',
            file: 'text_tool.html',
            category: 'text',
            desc: '支持 JSON 格式化/压缩、全局与连续按行去重、粘连文本拆分、提取关键词与高频词统计、行排序与批量整理。',
            tags: ['JSON', '去重拆分', '关键词', '文本整理']
        },
        {
            id: 'net_tool',
            icon: '🌐',
            name: '网络与换算工具箱',
            file: 'net_tool.html',
            category: 'net',
            desc: '支持公网 IP 与 IPv4/IPv6 归属查询、A/CNAME/MX/TXT/AAAA 记录解析、IPv4/IPv6 子网划分，以及 IP、容量、带宽、进制与时间戳换算。',
            tags: ['公网IP', 'DNS解析', '子网划分', '进制与换算']
        },
        {
            id: 'url_tool',
            icon: '🔗',
            name: '网址工具集',
            file: 'url_tool.html',
            category: 'text',
            desc: '支持 URL 编码/解码、链接结构拆解与追踪参数清理、从杂乱或同行粘连文本中批量提取网址、去重、补全协议与按域名归类。',
            tags: ['URL编解码', '参数清理', '批量提取', '域名归类']
        },
        {
            id: 'time_tool',
            icon: '⏰',
            name: '时间工具集',
            file: 'time_tool.html',
            category: 'time',
            desc: '集成万年历公历/农历与节假日/节气倒计时、自定义倒计时、日期间隔与加减推算、时间戳互转、周期计算与快捷时间格式复制。',
            tags: ['万年历农历', '节日倒计时', '日期推算', '时间戳']
        },
        {
            id: 'diff_tool',
            icon: '🔍',
            name: '文件内容差异对比',
            file: 'diff_tool.html',
            category: 'text',
            desc: '支持双栏粘贴与本地文件拖入对比，提供并排/统一视图、行内字符级高亮、忽略空白/空行/大小写、JSON 排序对比、差异跳转与导出 .patch。',
            tags: ['文本对比', '并排/统一', '行内高亮', 'JSON排序']
        },
        {
            id: 'bin_match_tool',
            icon: '📦',
            name: '库位匹配回填',
            file: 'bin_match_tool.html',
            category: 'text',
            desc: '按物料编码将库存表中的仓库位置批量匹配回填到其它 CSV/Excel 表格，支持按仓库与库存状态过滤、多库位合并、未匹配排查及导出 UTF-8 CSV。',
            tags: ['库存匹配', '库位回填', 'CSV', '批量导出']
        }
    ];

    let activeCategory = 'all';
    let openInNewTab = true;

    function loadFavs() {
        try {
            const raw = localStorage.getItem(FAV_KEY);
            const arr = raw ? JSON.parse(raw) : [];
            return new Set(Array.isArray(arr) ? arr : []);
        } catch (e) {
            return new Set();
        }
    }

    function saveFavs(setObj) {
        localStorage.setItem(FAV_KEY, JSON.stringify(Array.from(setObj)));
    }

    window.addEventListener('DOMContentLoaded', () => {
        if (localStorage.getItem(THEME_KEY) === 'dark') {
            document.body.classList.add('dark');
            document.getElementById('themeBtn').textContent = '☀️ 日间';
        }
        const savedOpenMode = localStorage.getItem(OPEN_MODE_KEY);
        if (savedOpenMode === 'self') {
            openInNewTab = false;
            document.getElementById('openModeBtn').textContent = '📄 当前页打开';
        }
        renderTools();
    });

    function toggleTheme() {
        const dark = document.body.classList.toggle('dark');
        localStorage.setItem(THEME_KEY, dark ? 'dark' : 'light');
        document.getElementById('themeBtn').textContent = dark ? '☀️ 日间' : '🌙 夜间';
    }

    function toggleOpenMode() {
        openInNewTab = !openInNewTab;
        localStorage.setItem(OPEN_MODE_KEY, openInNewTab ? 'blank' : 'self');
        document.getElementById('openModeBtn').textContent = openInNewTab ? '🗗 新标签打开' : '📄 当前页打开';
        renderTools();
    }

    function setCategory(cat) {
        activeCategory = cat;
        const map = {
            all: 'fltAll',
            fav: 'fltFav',
            text: 'fltText',
            net: 'fltNet',
            time: 'fltTime'
        };
        Object.keys(map).forEach(k => {
            document.getElementById(map[k]).classList.toggle('active-filter', k === cat);
        });
        renderTools();
    }

    function toggleFav(id) {
        const favs = loadFavs();
        if (favs.has(id)) favs.delete(id);
        else favs.add(id);
        saveFavs(favs);
        renderTools();
    }

    function renderTools() {
        const kw = document.getElementById('searchInput').value.trim().toLowerCase();
        const favs = loadFavs();

        const filtered = TOOLS.filter(item => {
            if (activeCategory === 'fav' && !favs.has(item.id)) return false;
            if (activeCategory !== 'all' && activeCategory !== 'fav' && item.category !== activeCategory) return false;
            if (!kw) return true;
            const hay = `${item.name} ${item.file} ${item.desc} ${item.tags.join(' ')}`.toLowerCase();
            return hay.includes(kw);
        });

        const grid = document.getElementById('toolGrid');
        const emptyTip = document.getElementById('emptyTip');

        if (filtered.length === 0) {
            grid.innerHTML = '';
            emptyTip.style.display = 'block';
            return;
        }
        emptyTip.style.display = 'none';

        const targetAttr = openInNewTab ? ' target="_blank" rel="noopener noreferrer"' : '';
        grid.innerHTML = filtered.map(item => {
            const isFav = favs.has(item.id);
            return `
                <article class="tool-card">
                    <div class="tool-top">
                        <div class="tool-head">
                            <div class="tool-title">
                                <span>${item.icon}</span>
                                <span>${item.name}</span>
                            </div>
                            <button class="star-btn ${isFav ? 'starred' : ''}" onclick="toggleFav('${item.id}')" title="收藏或取消收藏">
                                ${isFav ? '★ 已收藏' : '☆ 收藏'}
                            </button>
                        </div>
                        <div class="tool-file">./${item.file}</div>
                        <p class="tool-desc">${item.desc}</p>
                        <div class="tool-tags">
                            ${item.tags.map(t => `<span class="tag">${t}</span>`).join('')}
                        </div>
                    </div>
                    <div class="tool-foot">
                        <span class="tool-file">${item.file}</span>
                        <a class="btn-link btn-primary" href="./${item.file}"${targetAttr}>打开工具 →</a>
                    </div>
                </article>
            `;
        }).join('');
    }
</script>

</body>
</html>
```[cite: 2]

### 2. `README.md`（完整版）

```markdown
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
  - **排查与导出**：支持预览仅看未匹配行、一键复制 TSV 粘贴到 WPS/Excel，以及导出带 UTF-8 BOM 的新 CSV。

---

## 仓库目录建议

```text
note-web/
├── README.md          # 仓库与工具说明
├── index.html         # 网页主入口
├── index_tools.html   # 工具箱总导航
├── text_tool.html     # 文本处理小工具
├── net_tool.html      # 网络与换算工具箱
├── url_tool.html      # 网址工具集
├── time_tool.html     # 时间工具集
├── diff_tool.html     # 文件内容差异对比
├── bin_match_tool.html# 库位匹配回填工具
├── unit_tool.html     # 单位与汇率换算
├── kin_tool.html      # 亲戚称呼计算器与速查
└── iso.html           # ISO 3166-1 国家与地区代码查询
