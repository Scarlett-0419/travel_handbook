---
name: trip-handbook
description: 生成团建/旅行行程手册HTML页面，包含交互式地图、每日时间线、Day-Tab联动、景点卡片、酒店对比、餐厅推荐、大交通方案对比（机票/高铁/火车）、预算表和待办清单。支持部署到GitHub Pages。当用户提到"行程手册"、"团建攻略"、"旅行手册"、"查机票"、"查火车票"、"trip handbook"、"itinerary"或要求生成行程相关HTML时使用。
---

# 行程手册生成器

根据目的地和行程信息，生成一个完整的单文件交互式HTML行程手册，支持多种目的地风格主题，可部署到GitHub Pages。

## 工作流程

### Phase 1: 信息收集

**第一步（必问）**：通过 AskUserQuestion 确认以下核心信息，这些是后续所有模块的基础：

- **几个人去？** — 人数直接影响预算计算（人均）、酒店房型/间数、包车型号、餐厅推荐份量
- **去几天？** — 天数决定 Day-Tab 数量、每日路线规划、预算总额、住宿晚数
- **大交通方式？** — 飞机、高铁/火车、自驾？决定 Section 9 是大交通方案（机票卡片 or 火车卡片），以及预算表交通行的计算方式
- **当地出行方式？** — 包车全程、到地方再打车、租车自驾、公共交通为主？影响预算表当地交通行、每日时间轴的车程估算、是否需要规划停车场

**第二步**：继续确认以下信息：

- **目的地**：城市/地区名
- **出发城市**：用于查询大交通（机票/火车票）
- **日期**：出发日期-返回日期（配合天数确认具体日期，星期必须用代码验证）
- **行程文档**：如有docx/pdf先解析提取文字
- **高德地图API Key**：用户是否有（无则用Leaflet+OpenStreetMap替代）
- **住宿偏好**：预算/间/晚
- **特殊需求**：饮食禁忌、体力偏好、必去/必不去景点
- **机票偏好**（仅大交通选飞机时问）：舱位偏好（经济/公务）、时间偏好（红眼OK?）、廉航接受度、是否有里程会员
- **火车偏好**（仅大交通选高铁/火车时问）：座位偏好（二等座/一等座/商务座）、是否接受夜间卧铺

### Phase 2: 目的地风格确定

根据目的地自动匹配主题风格，修改CSS变量和视觉元素：

| 目的地类型 | 主色调 | 辅助色 | 典型场景 |
|-----------|--------|--------|---------|
| **沙漠** | `#f59e0b`(金沙) | `#dc2626`(赤岩) | 响沙湾、敦煌、中卫 |
| **草原** | `#10b981`(翠绿) | `#3b82f6`(天蓝) | 呼伦贝尔、辉腾锡勒、坝上 |
| **海岛** | `#0ea5e9`(海蓝) | `#f59e0b`(沙滩金) | 三亚、涠洲岛、舟山 |
| **山城** | `#8b5cf6`(雾紫) | `#10b981`(林绿) | 重庆、张家界、黄山 |
| **古城** | `#b45309`(古铜) | `#dc2626`(朱红) | 西安、丽江、凤凰 |
| **都市** | `#6366f1`(靛蓝) | `#f59e0b`(霓虹金) | 上海、成都、长沙 |

在CSS `:root` 中设置：
```css
:root {
  --primary: [主色调]; --secondary: [辅助色];
  --bg: #f8fafc; --card: #ffffff; --text: #1e293b; --muted: #64748b; --border: #e2e8f0;
}
```

每天分配一个颜色（循环使用5色）：amber → red → purple → green → blue。

### Phase 3: HTML结构生成

单文件HTML，完整结构见 [css-reference.md](css-reference.md)。核心组件：

#### 1. Hero头部（全屏风格）

全屏高度（min-height: 92vh），背景大图 + 暗色渐变遮罩 + 居中白色文字 + CTA按钮 + 底部滚动提示。

```html
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-badge">TEAM BUILDING {年份}</div>
    <h1 class="hero-title">{目的地}<br>{主题}团建手册</h1>
    <p class="hero-desc">{天数}晚{夜数}天 · {景点1} · {景点2} · {景点3}<br>{一句话描述}</p>
    <a href="#map-section" class="hero-cta">🗺️ 查看行程路线</a>
  </div>
  <div class="hero-scroll">
    <span>向下滑动</span>
    <span>▼</span>
  </div>
</section>
```

```css
.hero {
  position: relative; min-height: 92vh;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden;
}
.hero-bg {
  position: absolute; inset: 0;
  background: url('{hero_photo}') center/cover no-repeat;
}
.hero-bg::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(180deg,
    rgba(0,0,0,0.35) 0%, rgba(0,0,0,0.15) 40%, rgba(0,0,0,0.5) 100%);
}
.hero-content {
  position: relative; z-index: 2;
  text-align: center; color: #fff;
  padding: 0 24px; max-width: 800px;
  opacity: 0; transition: opacity 1s ease;
}
.hero-content.reveal { opacity: 1; }
.hero-badge {
  display: inline-block;
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255,255,255,0.2);
  padding: 6px 20px; border-radius: 100px;
  font-size: 14px; letter-spacing: 3px;
  margin-bottom: 20px; color: rgba(255,255,255,0.9);
}
.hero-title {
  font-size: clamp(36px, 7vw, 64px);
  font-weight: 900; line-height: 1.2;
  margin-bottom: 16px;
  text-shadow: 0 4px 20px rgba(0,0,0,0.3);
}
.hero-desc {
  font-size: clamp(16px, 2.5vw, 20px);
  color: rgba(255,255,255,0.85);
  margin-bottom: 32px; line-height: 1.8;
}
.hero-cta {
  display: inline-flex; align-items: center; gap: 8px;
  background: var(--primary); color: #fff;
  padding: 14px 36px; border-radius: 100px;
  font-size: 16px; font-weight: 700;
  text-decoration: none;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 20px rgba(16,185,129,0.4);
}
.hero-cta:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(16,185,129,0.5); }
.hero-scroll {
  position: absolute; bottom: 32px; left: 50%; transform: translateX(-50%);
  z-index: 2; color: rgba(255,255,255,0.6);
  font-size: 13px; letter-spacing: 2px;
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  animation: heroScroll 2s ease-in-out infinite;
}
@keyframes heroScroll {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(6px); }
}
```

Hero 内容在开屏动效中与 intro 交叉溶解（2.5s 时 intro 淡出，Hero 同步淡入）：
JS 中在 `intro.classList.add('settled')` 时同步触发 `heroContent.classList.add('reveal')`，两者在 2.5s 同时开始过渡。

#### 2. 数据统计条（Stats Bar）

Hero 与内容之间的渐变背景统计条，快速传达行程概览。

```html
<div class="stats-bar">
  <div class="stats-inner">
    <div class="stat-item"><div class="stat-num">5</div><div class="stat-label">天行程</div></div>
    <div class="stat-item"><div class="stat-num">9+</div><div class="stat-label">景点打卡</div></div>
    <div class="stat-item"><div class="stat-num">4</div><div class="stat-label">晚住宿</div></div>
    <div class="stat-item"><div class="stat-num">~4100</div><div class="stat-label">元/人预算</div></div>
  </div>
</div>
```

```css
.stats-bar {
  background: linear-gradient(135deg, [深色主色], [主色]);
  padding: 28px 24px;
}
.stats-inner {
  max-width: 1200px; margin: 0 auto;
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px;
}
.stat-item { text-align: center; color: #fff; }
.stat-num { font-family: var(--font-display); font-size: 32px; font-weight: 900; }
.stat-label { font-size: 13px; color: rgba(255,255,255,0.7); letter-spacing: 1px; margin-top: 2px; }
/* 移动端：2列 */
@media (max-width: 768px) {
  .stats-inner { grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .stat-num { font-size: 24px; }
}
```

#### 3. Day-Tab联动地图 + 每日面板

地图和每日内容通过 Day-Tab 系统联动：点击日期标签同时切换地图路线 + 下方内容面板。

**整体结构**：
```html
<section class="map-section" id="map-section">
  <div class="section-label">ROUTE MAP</div>
  <h2 class="section-title">行程路线图</h2>
  <p class="section-desc">点击日期标签查看每天的景点路线和详细行程安排</p>

  <div class="day-tabs" id="dayTabs">
    <button class="day-tab active" data-day="1" onclick="switchDay(1)">Day 1 · {主题}</button>
    <button class="day-tab" data-day="2" onclick="switchDay(2)">Day 2 · {主题}</button>
    <!-- 每天一个tab -->
  </div>

  <div id="map-container"></div>

  <div class="day-panels" id="dayPanels">
    <div class="day-panel active" data-day="1">
      <!-- 每天的内容面板 -->
    </div>
    <!-- 更多 day-panel... -->
  </div>
</section>
```

**Day-Tab CSS**：
```css
.day-tabs { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
.day-tab {
  padding: 10px 22px; border-radius: 100px;
  font-size: 14px; font-weight: 700;
  cursor: pointer; border: 2px solid transparent;
  background: #f1f5f9; color: var(--text-secondary);
  transition: all 0.3s ease;
  font-family: var(--font-body);
}
.day-tab:hover { background: #e2e8f0; }
.day-tab.active { color: #fff; border-color: transparent; }
.day-tab[data-day="1"].active { background: var(--day1); }
.day-tab[data-day="2"].active { background: var(--day2); }
/* 每天对应颜色 */

#map-container {
  width: 100%; height: 420px;
  border-radius: var(--card-radius);
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  border: 1px solid #e5e7eb;
}

.day-panel { display: none; }
.day-panel.active { display: block; animation: panelIn 0.4s ease; }
@keyframes panelIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
```

**Day-Tab JS联动逻辑**：
```js
function switchDay(day) {
  // 切换 tab 激活状态
  document.querySelectorAll('.day-tab').forEach(t =>
    t.classList.toggle('active', parseInt(t.dataset.day) === day));
  // 切换内容面板
  document.querySelectorAll('.day-panel').forEach(p =>
    p.classList.toggle('active', parseInt(p.dataset.day) === day));
  // 切换地图路线
  showDay(day);
}
```

**POI数据结构和地图路线**：
```js
const POI = {
  airport: { name: '白塔机场', coords: [40.85, 111.82], icon: '✈️' },
  hotel: { name: '香格里拉大酒店', coords: [40.81, 111.75], icon: '🏨' },
  oldstreet: { name: '塞上老街', coords: [40.82, 111.74], icon: '🏛️' },
  // ...每个景点
};
const DAY_ROUTES = {
  1: ['airport', 'hotel', 'oldstreet'],
  2: ['hotel', 'dazhao', 'oldstreet_deep'],
  // ...每天的路线
};

let markers = [];
let polyline = null;
function showDay(day) {
  // 清除旧标记和路线
  markers.forEach(m => map.removeLayer(m));
  if (polyline) map.removeLayer(polyline);
  markers = [];
  // 添加当天POI标记
  const route = DAY_ROUTES[day];
  const coords = [];
  route.forEach(key => {
    const poi = POI[key];
    const marker = L.circleMarker(poi.coords, {
      radius: 8, fillColor: getDayColor(day),
      fillOpacity: 0.9, color: '#fff', weight: 2
    }).bindPopup(`<strong>${poi.icon} ${poi.name}</strong>`);
    marker.addTo(map);
    markers.push(marker);
    coords.push(poi.coords);
  });
  // 画折线
  polyline = L.polyline(coords, {
    color: getDayColor(day), weight: 3, dashArray: '8 4', opacity: 0.7
  }).addTo(map);
  map.fitBounds(polyline.getBounds().pad(0.2));
}
```

**每日面板（Day Panel）内部结构**：
每个 Day Panel 包含：Day Header → Timeline（嵌套 Spot Card / Meal Card / Stay Card）→ Day Gallery

```html
<div class="day-panel" data-day="1">
  <div class="day-header">
    <div class="day-badge" style="background:var(--day1)">D1</div>
    <div class="day-header-text">
      <h3>{日主题}</h3>
      <div class="day-date">{日期} · {星期}</div>
    </div>
  </div>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-dot" style="border-color:var(--day1)"></div>
      <div class="tl-time">{时间}</div>
      <!-- 嵌入 Spot Card / Meal Card / Stay Card / 纯文本 -->
    </div>
    <!-- 更多时间轴节点 -->
  </div>
  <div class="day-gallery">
    <img src="..." alt="...">
    <!-- 横滚照片栏 -->
  </div>
</div>
```

**Day Header CSS**：
```css
.day-header { display: flex; align-items: center; gap: 14px; margin-bottom: 24px; }
.day-badge {
  display: inline-flex; align-items: center; justify-content: center;
  width: 48px; height: 48px; border-radius: 14px;
  font-family: var(--font-display);
  font-size: 18px; font-weight: 900; color: #fff;
}
.day-header-text h3 { font-size: 22px; font-weight: 700; line-height: 1.3; }
.day-header-text .day-date { font-size: 13px; color: var(--text-muted); }
```

**Timeline CSS**：
```css
.timeline { position: relative; padding-left: 28px; }
.timeline::before {
  content: ''; position: absolute; left: 8px; top: 8px; bottom: 8px;
  width: 2px; background: #e5e7eb;
}
.tl-item { position: relative; margin-bottom: 16px; }
.tl-dot {
  position: absolute; left: -24px; top: 6px;
  width: 12px; height: 12px; border-radius: 50%;
  border: 2px solid #e5e7eb; background: #fff;
}
.tl-time { font-size: 13px; font-weight: 700; color: var(--text-muted); margin-bottom: 4px; }
```

#### 4. 景点卡片（Spot Card）+ 餐食卡片（Meal Card）+ 住宿卡片（Stay Card）

嵌入 Timeline 的 `.tl-item` 中，与时间轴节点对应。

**景点卡片（Spot Card）**：
```html
<div class="spot-card">
  <img src="{景点图}" alt="{景点名}">
  <h4>{景点名}</h4>
  <p>{景点描述，2-3句话}</p>
  <div class="spot-tip">💡 {门票/游玩建议/注意事项}</div>
</div>
```

```css
.spot-card {
  background: #fff; border-radius: var(--card-radius);
  box-shadow: var(--card-shadow);
  padding: 20px; margin-top: 8px;
  border: 1px solid #f0f0f0;
  transition: box-shadow 0.3s;
}
.spot-card:hover { box-shadow: var(--card-shadow-hover); }
.spot-card img {
  width: 100%; height: 200px; object-fit: cover;
  border-radius: 12px; margin-bottom: 14px;
}
.spot-card h4 { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
.spot-card p { font-size: 14px; color: var(--text-secondary); line-height: 1.8; margin-bottom: 10px; }
.spot-tip {
  background: #fef3c7; border-left: 3px solid var(--accent-amber);
  padding: 10px 14px; border-radius: 0 8px 8px 0;
  font-size: 13px; color: #92400e;
}
.spot-tip.green {
  background: var(--primary-light); border-left-color: var(--primary);
  color: #065f46;
}
```

**餐食卡片（Meal Card）**：
```html
<div class="meal-card">
  <h4>🍽️ {店名}（{早/午/晚餐}）</h4>
  <p>{推荐菜品}。人均{X}元。<br>📍 地址：{地址}</p>
</div>
```

```css
.meal-card {
  background: linear-gradient(135deg, #fef3c7, #fde68a33);
  border-radius: var(--card-radius);
  padding: 20px; margin-top: 8px;
  border: 1px solid #fde68a;
}
.meal-card h4 { font-size: 16px; font-weight: 700; color: #92400e; margin-bottom: 4px; }
.meal-card p { font-size: 14px; color: #78350f; line-height: 1.7; }
```

**住宿卡片（Stay Card）**：
```html
<div class="stay-card">
  <h4>🏨 住宿：{酒店名}</h4>
  <p>¥{价格}/晚 · {房型} · <a href="{携程链接}" target="_blank">携程预订 →</a></p>
</div>
```

```css
.stay-card {
  background: linear-gradient(135deg, #dbeafe, #bfdbfe33);
  border-radius: var(--card-radius);
  padding: 20px; margin-top: 8px;
  border: 1px solid #93c5fd;
}
.stay-card h4 { font-size: 16px; font-weight: 700; color: #1e40af; margin-bottom: 4px; }
.stay-card p { font-size: 14px; color: #1e3a5f; }
.stay-card a { color: var(--secondary); font-weight: 700; text-decoration: underline; }
```

**每日照片画廊（Day Gallery）**：
```html
<div class="day-gallery">
  <img src="..." alt="...">
  <img src="..." alt="...">
</div>
```

```css
.day-gallery {
  display: flex; gap: 10px; overflow-x: auto;
  margin-top: 20px; padding-bottom: 8px;
  scrollbar-width: thin;
}
.day-gallery::-webkit-scrollbar { height: 4px; }
.day-gallery::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
.day-gallery img {
  flex-shrink: 0; width: 200px; height: 140px;
  object-fit: cover; border-radius: 12px;
  border: 1px solid #e5e7eb;
}
```

#### 5. Tab方案切换
当某天有备选方案时（如A/B两种路线）：
```html
<div class="plan-tabs">
  <button class="plan-tab active" data-panel="d4A">方案A</button>
  <button class="plan-tab" data-panel="d4B">方案B</button>
</div>
<div class="plan-panel active" id="d4A">...</div>
<div class="plan-panel" id="d4B">...</div>
<!-- 共享内容（如住宿推荐）放panel外面 -->
```
JS切换逻辑：
```js
document.querySelectorAll('.plan-tab').forEach(tab => {
  tab.addEventListener('click', () => {
    const panel = tab.dataset.panel;
    tab.closest('.day-card').querySelectorAll('.plan-tab').forEach(t => t.classList.remove('active'));
    tab.closest('.day-card').querySelectorAll('.plan-panel').forEach(p => p.classList.remove('active'));
    tab.classList.add('active');
    document.getElementById(panel).classList.add('active');
  });
});
```

#### 6. 住宿对比（增强版）
两种风格并排：体验派 vs 舒适派。每个酒店卡片包含：类型标签、评分、htag优劣势、推荐理由段落、真实携程链接。

```html
<section class="section" id="hotels">
  <div class="section-label">ACCOMMODATION</div>
  <h2 class="section-title">住宿安排</h2>
  <p class="section-desc">精选两种风格酒店，满足不同需求</p>
  <div class="hotel-grid">
    <div class="hotel-card" style="border-left:3px solid #f59e0b;">
      <span class="htag-tag" style="background:#fef3c7;color:#92400e;">体验派</span>
      <h4>{酒店名}</h4>
      <div class="hotel-meta">★★★★ · 携程评分 {X.X}（{N}条评价）</div>
      <div class="hotel-price">¥{价格}<span> /晚</span></div>
      <span class="htag">{优势1}</span>
      <span class="htag">{优势2}</span>
      <span class="htag con">{劣势1}</span>
      <p style="font-size:14px;color:var(--text-secondary);margin-top:12px;line-height:1.7;">
        💡 推荐理由：{2-3句话说明为什么推荐这个酒店}
      </p>
      <a class="hotel-link" href="https://hotels.ctrip.com/hotels/detail/?hotelId={ID}&checkIn={YYYY-MM-DD}&checkOut={YYYY-MM-DD}" target="_blank">携程预订 →</a>
    </div>
    <div class="hotel-card" style="border-left:3px solid #3b82f6;">
      <span class="htag-tag" style="background:#dbeafe;color:#1e40af;">舒适派</span>
      <!-- 同样结构 -->
    </div>
  </div>
</section>
```

**Hotel Card CSS**：
```css
.hotel-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.hotel-card {
  background: #fff; border-radius: var(--card-radius);
  box-shadow: var(--card-shadow); padding: 20px;
  border: 1px solid #f0f0f0;
  transition: box-shadow 0.3s;
}
.hotel-card:hover { box-shadow: var(--card-shadow-hover); }
.hotel-card h4 { font-size: 18px; margin-bottom: 8px; }
.hotel-card .hotel-meta { font-size: 14px; color: var(--text-secondary); margin-bottom: 10px; }
.hotel-card .hotel-price {
  font-family: var(--font-display);
  font-size: 24px; font-weight: 900; color: var(--accent-red);
}
.hotel-card .hotel-price span { font-size: 13px; font-weight: 400; color: var(--text-muted); }
.hotel-link {
  display: inline-flex; align-items: center; gap: 6px;
  margin-top: 12px; padding: 8px 18px;
  background: var(--secondary); color: #fff;
  border-radius: 100px; font-size: 13px; font-weight: 700;
  text-decoration: none; transition: background 0.2s;
}
.hotel-link:hover { background: #2563eb; }

/* Hotel tags */
.htag {
  display: inline-block; font-size: 12px; padding: 3px 10px;
  border-radius: 99px; background: #e0e7ff; color: #4338ca;
  font-weight: 600; margin: 2px 2px;
}
.htag.con { background: #fef3c7; color: #92400e; }

@media (max-width: 768px) {
  .hotel-grid { grid-template-columns: 1fr; }
}
```

**携程链接格式**（必须包含真实 hotelId + checkIn + checkOut）：
`https://hotels.ctrip.com/hotels/detail/?hotelId={hotelId}&checkIn={YYYY-MM-DD}&checkOut={YYYY-MM-DD}`

**hotelId获取方式**：在携程搜索对应酒店，从详情页URL中提取数字ID，不可凭空编造。

#### 7. 餐厅推荐卡片
```html
<div class="meal-rec">
  <h5>🍜 {日期} 三餐推荐</h5>
  <div class="meal-item">
    <div class="meal-icon">🌅/☀️/🌙</div>
    <div class="meal-info">
      <div class="meal-name">【早/午/晚餐】{店名}</div>
      <div class="meal-addr">{地址}</div>
      <div class="meal-tags">
        <span class="meal-tag star">{榜单}</span>
        <span class="meal-tag price">人均{X}元</span>
        <span class="meal-tag must">{必点菜}</span>
      </div>
    </div>
  </div>
</div>
```
策略：每晚不同菜系，避免重复（如一涮一烤一特色）。

#### 8. 预算表 + 待办清单（增强版）

**预算表**：用渐变表头 + 引用具体航班号/酒店名的明细行。

```html
<section class="section" id="budget">
  <div class="section-label">BUDGET</div>
  <h2 class="section-title">预算明细</h2>
  <table class="budget-table">
    <thead>
      <tr><th>项目</th><th>明细</th><th>人均</th></tr>
    </thead>
    <tbody>
      <tr><td>✈️/🚄 往返大交通</td><td>去程 {航班号/车次} ¥{价格} + 返程 {航班号/车次} ¥{价格}</td><td>¥{总价}</td></tr>
      <tr><td>🏨 酒店（{N}晚）</td><td>{酒店名} · {房型}</td><td>¥{人均}</td></tr>
      <tr><td>🏕️ 蒙古包（{N}晚）</td><td>{酒店名}</td><td>¥{人均}</td></tr>
      <tr><td>🍽️ 餐饮</td><td>{N}天三餐 + 特色体验</td><td>¥{人均}</td></tr>
      <tr><td>🎫 门票</td><td>{景点列表}</td><td>¥{人均}</td></tr>
      <tr><td>🚗 当地交通</td><td>{根据出行方式填写，见下方说明}</td><td>¥{人均}</td></tr>
      <tr class="total-row"><td>合计</td><td></td><td>≈ ¥{总计} / 人</td></tr>
    </tbody>
  </table>
</section>
```

**当地交通行填写规则**（根据 Phase 1 收集的出行方式）：
- **包车全程**：`全程{N}座商务车 + 司机 · {N}天`，费用搜索当地包车价格
- **到地方打车**：`市区打车/网约车 · {N}天`，根据每天景点间距离估算日均打车费
- **租车自驾**：拆为两行 — 租车费 `租车{车型} · {N}天 · {平台名}` + 油费 `预估{总公里数}km · 油耗{L/100km} · 油价`
- **公共交通**：`地铁/公交 · {N}天`，根据景点间地铁票价估算

**租车油费估算方法**：
1. 用高德/百度地图查询各天景点间驾车距离，累加得到总公里数
2. 按车型估算百公里油耗（轿车约7-8L，SUV约9-11L，商务车约12-14L）
3. 搜索目的地当前油价（如"北京92号汽油价格"）
4. 油费 = 总公里数 ÷ 100 × 百公里油耗 × 油价，结果取整
5. 额外考虑：高速过路费、停车费（景区/酒店），可加一行或合并到交通行

```css
.budget-table {
  width: 100%; border-collapse: collapse;
  background: #fff; border-radius: var(--card-radius);
  overflow: hidden; box-shadow: var(--card-shadow);
}
.budget-table th {
  background: linear-gradient(135deg, [深色主色], [主色]);
  color: #fff; padding: 14px 16px;
  font-size: 14px; font-weight: 700; text-align: left;
}
.budget-table td {
  padding: 12px 16px; font-size: 14px;
  border-bottom: 1px solid #f0f0f0;
}
.budget-table tr:last-child td { border-bottom: none; }
.budget-table .total-row { background: #f0fdf4; font-weight: 700; }
.budget-table .total-row td { font-size: 16px; color: var(--primary-dark); }
```

**关键**：机票行必须引用具体航班号和对应价格（从机票方案中获取），不可使用估算值。预算总额必须与各行明细加总一致。

**待办清单**：交互网格，支持点击打勾/划线。

```html
<section class="section" id="checklist">
  <div class="section-label">CHECKLIST</div>
  <h2 class="section-title">出行清单</h2>
  <div class="checklist-grid">
    <div class="check-group">
      <h4>📋 证件与预订</h4>
      <div class="check-item" onclick="this.classList.toggle('checked')">
        <div class="check-box"></div><span>身份证原件</span>
      </div>
      <div class="check-item" onclick="this.classList.toggle('checked')">
        <div class="check-box"></div><span>机票确认单打印</span>
      </div>
      <!-- 更多待办项 -->
    </div>
    <div class="check-group">
      <h4>👕 衣物装备</h4>
      <!-- 同类结构 -->
    </div>
    <div class="check-group">
      <h4>💊 健康与防护</h4>
      <!-- 同类结构 -->
    </div>
  </div>
</section>
```

```css
.checklist-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.check-group {
  background: #fff; border-radius: var(--card-radius);
  box-shadow: var(--card-shadow); padding: 20px;
  border: 1px solid #f0f0f0;
}
.check-group h4 { font-size: 16px; margin-bottom: 12px; display: flex; align-items: center; gap: 8px; }
.check-item {
  display: flex; align-items: center; gap: 10px;
  padding: 8px 0; font-size: 14px;
  cursor: pointer; user-select: none;
}
.check-box {
  width: 20px; height: 20px; border-radius: 6px;
  border: 2px solid #d1d5db; flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.2s;
}
.check-item.checked .check-box {
  background: var(--primary); border-color: var(--primary);
}
.check-item.checked .check-box::after {
  content: '✓'; color: #fff; font-size: 12px; font-weight: 700;
}
.check-item.checked span { text-decoration: line-through; color: var(--text-muted); }

@media (max-width: 768px) {
  .checklist-grid { grid-template-columns: 1fr; }
}
```

#### 9. 大交通方案对比（机票/火车）

根据 Phase 1 收集的大交通方式，展示对应的交通卡片。支持飞机、高铁/火车两种模式，共用相同的卡片布局和 CSS 体系。

**飞机模式**（大交通选飞机时）：
```html
<section class="flight-section" id="flights">
  <h2 class="section-title">✈️ 机票方案</h2>
  <!-- 去程 -->
  <div class="flight-leg">
    <h4>去程 · {出发城市} → {目的地} · {日期}</h4>
    <div class="flight-options">
      <div class="flight-card recommended">
        <div class="flight-airline">{航司} {航班号}</div>
        <div class="flight-time">
          <span class="flight-dep">{出发时间}</span>
          <span class="flight-arrow">→</span>
          <span class="flight-arr">{到达时间}</span>
        </div>
        <div class="flight-duration">{飞行时长}</div>
        <div class="flight-airport">{出发机场} → {到达机场}</div>
        <div class="flight-price">¥{价格}</div>
        <div class="flight-tags">
          <span class="flight-tag best">性价比最优</span>
          <span class="flight-tag">直飞</span>
        </div>
        <a class="flight-book-link" href="{订票链接}" target="_blank">查看/预订</a>
      </div>
      <!-- 更多航班卡片... -->
    </div>
    <p class="flight-rec">💡 推荐 {航班号} {推荐理由}。价格为查询时参考，以实际预订为准。</p>
  </div>
  <!-- 返程同理 -->
</section>
```

**高铁/火车模式**（大交通选高铁或火车时）：
```html
<section class="flight-section" id="flights">
  <h2 class="section-title">🚄 高铁方案</h2>
  <div class="flight-leg">
    <h4>去程 · {出发城市} → {目的地} · {日期}</h4>
    <div class="flight-options">
      <div class="flight-card recommended">
        <div class="flight-airline">{车次} · {座席类型}</div>
        <div class="flight-time">
          <span class="flight-dep">{出发时间}</span>
          <span class="flight-arrow">→</span>
          <span class="flight-arr">{到达时间}</span>
        </div>
        <div class="flight-duration">{运行时长}</div>
        <div class="flight-airport">{出发站} → {到达站}</div>
        <div class="flight-price">¥{价格}</div>
        <div class="flight-tags">
          <span class="flight-tag best">推荐</span>
          <span class="flight-tag">高铁</span>
        </div>
        <a class="flight-book-link" href="https://www.12306.cn/" target="_blank">12306购票 →</a>
      </div>
      <!-- 更多车次卡片... -->
    </div>
    <p class="flight-rec">💡 推荐 {车次} {推荐理由，如"G开头高铁2小时直达，二等座¥175性价比最高"}。价格为查询时参考，以实际购票为准。</p>
  </div>
  <!-- 返程同理 -->
</section>
```

CSS 和 JS 排序交互与机票模式完全相同（复用 `.flight-card` 体系），仅数据字段含义不同：
- `.flight-airline` → 车次 + 座席（如"G2412 · 二等座"）
- `.flight-duration` → 运行时长（如"2小时18分"）
- `.flight-airport` → 出发站/到达站（如"北京北站 → 呼和浩特东站"）
- 标签可展示：高铁、动车、直达、卧铺、始发 等
- 订票链接统一指向 `https://www.12306.cn/`

**CSS要点**：
```css
.flight-section { background: var(--card); border-radius: 12px; padding: 20px; margin-bottom: 20px; }
.flight-leg { margin-bottom: 16px; }
.flight-leg h4 { color: var(--primary); margin: 12px 0 8px; font-size: 15px; }
.flight-options { display: flex; gap: 12px; overflow-x: auto; padding-bottom: 8px; align-items: stretch; }
.flight-card {
  flex: 0 0 220px; border: 1px solid var(--border); border-radius: 10px;
  padding: 14px; background: #fff; position: relative; transition: box-shadow .2s;
  display: flex; flex-direction: column; gap: 4px;
}
.flight-card:hover { box-shadow: 0 2px 12px rgba(0,0,0,.08); }
.flight-card.recommended { border-color: var(--primary); border-width: 2px; }
.flight-airline { font-weight: 600; font-size: 14px; margin-bottom: 6px; }
.flight-time { font-size: 18px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
.flight-arrow { color: var(--muted); font-size: 14px; }
.flight-duration { font-size: 12px; color: var(--muted); margin: 4px 0; }
.flight-airport { font-size: 12px; color: var(--muted); }
.flight-price { font-size: 20px; font-weight: 800; color: #dc2626; margin: 8px 0 4px; }
.flight-tags { display: flex; gap: 4px; flex-wrap: wrap; flex: 1; align-content: flex-start; }
.flight-tag { font-size: 11px; padding: 2px 8px; border-radius: 99px; background: #e0e7ff; color: #4338ca; }
.flight-tag.best { background: #dcfce7; color: #166534; }
.flight-book-link {
  display: block; text-align: center; margin-top: 12px; padding: 6px;
  background: var(--primary); color: #fff; border-radius: 6px; text-decoration: none; font-size: 13px;
}
.flight-book-link:hover { background: var(--primary-dark); }
.flight-tag.urgent { background: #fef2f2; color: #dc2626; }  /* 紧急标签：如"剩4张" */
.flight-rec {
  font-size: 14px; color: var(--text-secondary);
  line-height: 1.7; margin-top: 8px;
  padding: 12px 16px;
  background: #f0fdf4; border-left: 3px solid #10b981;
  border-radius: 0 8px 8px 0;
}
```

**JS排序交互**（可选）：
```js
// 提供按价格/时间/时长排序
document.querySelectorAll('.flight-sort-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    const sortBy = btn.dataset.sort; // 'price' | 'dep' | 'duration'
    const leg = btn.closest('.flight-leg');
    const container = leg.querySelector('.flight-options');
    const cards = [...container.querySelectorAll('.flight-card')];
    cards.sort((a, b) => {
      if (sortBy === 'price') return parseFloat(a.dataset.price) - parseFloat(b.dataset.price);
      if (sortBy === 'dep') return a.dataset.dep.localeCompare(b.dataset.dep);
      if (sortBy === 'duration') return parseFloat(a.dataset.durationMin) - parseFloat(b.dataset.durationMin);
    });
    cards.forEach(c => container.appendChild(c));
  });
});
```

#### 大交通搜索策略

根据 Phase 1 确认的大交通方式，选择对应的搜索流程。

**飞机模式**：

**查询流程**：
1. 根据用户提供的出发城市、目的地、日期，用 WebSearch 搜索航班信息
2. 搜索关键词示例：`{出发城市}到{目的地} {日期} 机票` 或 `{出发城市}飞{目的地}航班 {日期}`
3. 优先从携程、去哪儿、飞猪等平台提取结果
4. 如果搜索结果不够具体，用 WebFetch 访问具体航班搜索页面获取详情

**推荐策略（每个方向提供3-5个选项）**：
- **性价比之选**（标 `best` tag）：价格适中 + 时间合理 + 直飞优先
- **最早到达**：当天最早出发且到达时间合理的航班
- **最晚出发**：适合当天还有事务、下班后赶飞机的场景
- **最省钱**：最低价选项（可能是廉航或中转）
- **最舒适**（如有公务舱需求）：公务舱/头等舱最优选项

**信息验证**：
- 航班号、起降时间必须从搜索结果中提取，不可凭经验编造
- 价格为搜索时的参考价，需在卡片底部注明"价格为查询时参考，以实际预订为准"
- 如有中转，需标明中转城市和中转等待时间

**订票链接**：
- 携程：`https://flights.ctrip.com/online/list/oneway-{出发机场代码}-{到达机场代码}?depdate={YYYY-MM-DD}`
- 去哪儿：`https://flight.qunar.com/site/oneway_list.htm?searchDepartureAirport={出发城市}&searchArrivalAirport={目的地}&searchDepartureTime={YYYY-MM-DD}`
- 飞猪：`https://www.fliggy.com/` （引导用户自行搜索）
- 如搜索到具体航班页面URL，优先使用精确链接

**高铁/火车模式**：

**查询流程**：
1. 用 WebSearch 搜索车次信息：`{出发城市}到{目的地} {日期} 高铁` 或 `{出发城市}到{目的地} 火车时刻表`
2. 优先从 12306、携程火车票、高铁管家等平台提取结果
3. 也可用浏览器访问 `https://kyfw.12306.cn/otn/leftTicket/init?linktypeid=dc&fs={出发站缩写}&ts={到达站缩写}&date={YYYY-MM-DD}` 获取实时车次

**推荐策略（每个方向提供3-5个选项）**：
- **性价比之选**（标 `best` tag）：G开头高铁 + 二等座 + 时间合理
- **最快到达**：运行时长最短的车次
- **最省钱**：K/T字头普快硬座/硬卧（适合夜间出行）
- **最舒适**：商务座或一等座
- **夜间卧铺**（如用户接受）：Z/T字头卧铺，节省一晚住宿

**信息验证**：
- 车次号、出发/到达站、运行时长必须从搜索结果提取，不可编造
- 座位价格（二等座/一等座/商务座/硬卧/软卧）需注明对应座席
- 在卡片底部注明"价格为查询时参考，以实际购票为准"

**订票链接**：统一指向 `https://www.12306.cn/`，或搜索到的具体车次查询页URL

#### 10. 城市开屏动效（City Intro）

页面最顶部的全屏动效，自动播放，3-4秒后过渡到静态 Hero。

**HTML结构**：
```html
<!-- 动效层 - 播放结束后 opacity:0 + pointer-events:none -->
<div class="intro" id="intro">
  <div class="intro__photo" id="photo"></div>
  <div class="intro__overlay"></div>
  <div class="text-area">
    <div class="city-name" id="cityName">
      <span class="char">呼</span><span class="char">和</span>
      <span class="char">浩</span><span class="char">特</span>
    </div>
    <div class="deco-line" id="decoLine"></div>
    <div class="city-sub" id="citySub">{主题语} · 团建手册</div>
  </div>
  <div class="bottom-bar" id="bottomBar"></div>
  <div class="scroll-hint" id="scrollHint">↓ 向下滚动查看行程</div>
</div>
```

**CSS 核心**：
```css
.intro {
  position: fixed; inset: 0; z-index: 100;
  background: #0f172a; overflow: hidden;
  opacity: 1; transition: opacity 1.2s ease;
}
.intro.settled { z-index: 1; opacity: 0; pointer-events: none; }
.intro__photo {
  position: absolute; inset: -5%;
  background: url('{hero_photo}') center/cover no-repeat;
  transform: scale(1.15);
  opacity: 0.3;
  transition: transform 2.8s cubic-bezier(0.16, 1, 0.3, 1), opacity 2.2s ease-out;
}
.intro__photo.reveal {
  transform: scale(1);
  opacity: 1;
}
.city-name {
  font-family: var(--font-display);
  font-size: clamp(56px, 15vw, 130px); font-weight: 900;
  letter-spacing: 0.25em; color: #fff;
}
.city-name .char {
  display: inline-block; opacity: 0;
  filter: blur(20px); transform: translateY(16px) scale(1.05);
  transition: all 1s cubic-bezier(0.16, 1, 0.3, 1);
}
/* 交错延迟形成波次 */
.city-name .char:nth-child(1) { transition-delay: 0s; }
.city-name .char:nth-child(2) { transition-delay: 0.12s; }
.city-name .char:nth-child(3) { transition-delay: 0.24s; }
.city-name .char:nth-child(4) { transition-delay: 0.36s; }
.city-name.reveal .char {
  opacity: 1; filter: blur(0); transform: translateY(0) scale(1);
}
```

**JS触发**：
```js
setTimeout(() => {
  cityName.classList.add('reveal');
  photo.classList.add('reveal');      // 照片缩放+淡入
  bottomBar.classList.add('reveal');
  setTimeout(() => { decoLine.classList.add('reveal'); citySub.classList.add('reveal'); }, 600);
  setTimeout(() => { scrollHint.classList.add('visible'); }, 2000);
  setTimeout(() => { intro.classList.add('settled'); heroContent.classList.add('reveal'); }, 2500);  // 交叉溶解
  setTimeout(() => { body.classList.add('done'); }, 3800);
}, 500);
```

**动效规则**：
- 页面加载 0.5s 后自动开始，无需交互触发
- 城市名波次溶解（blur→clear，staggered 0.12s/字）
- 底图从 scale(1.15) + opacity(0.3) 缓慢缩放到 scale(1) + opacity(1)（2.8s cubic-bezier），呈现电影片头般的慢推镜头感
- **2.5s 时 intro 层开始淡出（opacity 1→0, 1.2s ease），同时 Hero 内容淡入**，形成交叉溶解过渡
- **不使用灰度→彩色的滤镜变化**，改用缩放+透明度的物理运动感
- 3.8s 后 body 允许滚动，intro 层 pointer-events: none
- 不使用打字机效果（一个字一个字蹦出来太机械）

#### 11. 侧边导航栏（Book TOC 风格）

固定左侧220px宽的目录导航，带章节编号、左竖线指示器、阅读进度条。仅在宽屏（≥1441px）显示，移动端改为右下角浮动按钮+抽屉。

**HTML结构**：
```html
<!-- 桌面端侧边导航 -->
<nav class="sidenav" id="sidenav">
  <div class="sidenav-title">目录</div>
  <div class="sidenav-links">
    <a href="#map-section" data-section="map-section"><span class="ch-num">01</span>行程路线</a>
    <a href="#hotels" data-section="hotels"><span class="ch-num">02</span>住宿安排</a>
    <a href="#flights" data-section="flights"><span class="ch-num">03</span>机票方案</a>
    <a href="#budget" data-section="budget"><span class="ch-num">04</span>预算明细</a>
    <a href="#checklist" data-section="checklist"><span class="ch-num">05</span>出行清单</a>
  </div>
  <div class="sidenav-progress">
    <div class="sidenav-progress-bar"><div class="sidenav-progress-fill" id="progressFill"></div></div>
    <div class="sidenav-progress-label">阅读进度</div>
  </div>
</nav>

<!-- 移动端浮动目录按钮 + 抽屉 -->
<button class="toc-fab" id="tocFab" aria-label="目录">☰</button>
<div class="toc-drawer" id="tocDrawer">
  <div class="toc-drawer-bg" id="tocBg"></div>
  <div class="toc-drawer-content">
    <button class="toc-drawer-close" id="tocClose">✕</button>
    <div class="sidenav-title">目录</div>
    <div class="sidenav-links">
      <!-- 与桌面端相同的链接列表 -->
    </div>
  </div>
</div>
```

**CSS**：
```css
.sidenav {
  position: fixed; left: 0; top: 0; bottom: 0; z-index: 500;
  width: 220px;
  background: rgba(255,255,255,0.6);
  backdrop-filter: blur(24px) saturate(1.3);
  -webkit-backdrop-filter: blur(24px) saturate(1.3);
  border-right: 1px solid rgba(0,0,0,0.04);
  display: flex; flex-direction: column;
  padding: 80px 0 32px;
  transform: translateX(-100%);
  transition: transform 0.5s cubic-bezier(0.16,1,0.3,1), opacity 0.4s;
  opacity: 0;
}
.sidenav.visible { transform: translateX(0); opacity: 1; }
.sidenav-title {
  font-family: var(--font-display);
  font-size: 13px; font-weight: 700;
  color: var(--text-muted);
  letter-spacing: 3px; text-transform: uppercase;
  padding: 0 28px; margin-bottom: 24px;
}
.sidenav-links a {
  display: flex; align-items: baseline; gap: 12px;
  padding: 11px 28px;
  font-size: 14px; font-weight: 500;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.25s, background 0.25s;
  border-left: 3px solid transparent;
}
.sidenav-links a .ch-num {
  font-family: var(--font-display);
  font-size: 12px; font-weight: 700;
  color: var(--text-muted); min-width: 20px; opacity: 0.5;
}
.sidenav-links a:hover { color: var(--primary); background: rgba(16,185,129,0.04); }
.sidenav-links a.active {
  color: var(--primary); font-weight: 600;
  border-left-color: var(--primary);
  background: rgba(16,185,129,0.06);
}
.sidenav-links a.active .ch-num { color: var(--primary); opacity: 1; }

/* 阅读进度条 */
.sidenav-progress { margin-top: auto; padding: 0 28px; }
.sidenav-progress-bar { width: 100%; height: 2px; background: #eee; border-radius: 2px; overflow: hidden; }
.sidenav-progress-fill { height: 100%; width: 0; background: var(--primary); transition: width 0.3s ease; }
.sidenav-progress-label { font-size: 11px; color: var(--text-muted); margin-top: 6px; }

/* 宽屏：显示侧边栏，内容区右移 */
@media (min-width: 1441px) {
  .hero, .stats-bar, .map-section, .section, .footer { margin-left: 220px; }
  .map-section, .section { max-width: calc(1200px + 220px); }
}
/* ≤1440px：隐藏侧边栏，显示浮动按钮 */
@media (max-width: 1440px) {
  .sidenav { display: none; }
  .toc-fab { display: flex; align-items: center; justify-content: center; }
}

/* 移动端浮动按钮 */
.toc-fab {
  display: none;
  position: fixed; bottom: 24px; right: 24px; z-index: 600;
  width: 52px; height: 52px; border-radius: 50%;
  background: var(--primary); color: #fff;
  border: none; box-shadow: 0 4px 16px rgba(16,185,129,0.35);
  font-size: 20px; cursor: pointer;
}
/* 移动端抽屉 */
.toc-drawer { display: none; position: fixed; inset: 0; z-index: 550; }
.toc-drawer.open { display: flex; }
.toc-drawer-bg { position: absolute; inset: 0; background: rgba(0,0,0,0.3); }
.toc-drawer-content {
  position: absolute; left: 0; top: 0; bottom: 0;
  width: 280px; background: #fff;
  padding: 40px 0 32px;
  box-shadow: 4px 0 24px rgba(0,0,0,0.1);
  animation: drawerIn 0.3s ease;
}
@keyframes drawerIn { from { transform: translateX(-100%); } to { transform: translateX(0); } }
```

**JS（Scroll Spy + 进度条 + 侧边栏显示/隐藏 + 移动端抽屉）**：
```js
// 侧边栏在 intro 结束后显示
setTimeout(() => sidenav.classList.add('visible'), 3800);

// Scroll Spy：滚动时高亮当前所在section
const sections = document.querySelectorAll('[id]');
const links = document.querySelectorAll('.sidenav-links a');
window.addEventListener('scroll', () => {
  let current = '';
  sections.forEach(s => {
    if (window.scrollY >= s.offsetTop - 200) current = s.id;
  });
  links.forEach(a => a.classList.toggle('active', a.dataset.section === current));
  // 进度条
  const scrollPct = window.scrollY / (document.body.scrollHeight - window.innerHeight) * 100;
  progressFill.style.width = scrollPct + '%';
});

// 移动端抽屉开关
tocFab.addEventListener('click', () => tocDrawer.classList.add('open'));
tocBg.addEventListener('click', () => tocDrawer.classList.remove('open'));
tocClose.addEventListener('click', () => tocDrawer.classList.remove('open'));
// 点击抽屉内链接后自动关闭
tocDrawer.querySelectorAll('a').forEach(a =>
  a.addEventListener('click', () => tocDrawer.classList.remove('open')));
```

#### 12. Footer

页面底部渐变背景收尾区域。

```html
<footer class="footer">
  <div class="footer-title">{目的地}团建手册</div>
  <p>{日期} · {人数}人 · 祝旅途愉快</p>
</footer>
```

```css
.footer {
  background: linear-gradient(135deg, [深色主色], [主色]);
  padding: 40px 24px; text-align: center; color: rgba(255,255,255,0.7);
}
.footer-title {
  font-family: var(--font-display);
  font-size: 22px; font-weight: 700; color: #fff;
  margin-bottom: 8px;
}
.footer p { font-size: 14px; }
```

### Phase 3.5: 内容区 UI/UX 设计规范

Hero 下方的内容区采用现代简约风格：全宽大图 + 圆角卡片 + 数据浮层，视觉干净大气。

#### 全局基础样式

```css
body {
  background: #fafafa;
  color: var(--text);
  line-height: 1.7;
}

/* 内容区容器 */
.section {
  padding: 60px 24px;
  max-width: 1200px;
  margin: 0 auto;
}
.section-alt {
  background: #fff;
  padding: 60px 24px;
}
.section-full {
  position: relative;
  padding: 80px 24px;
  background-size: cover;
  background-position: center;
}
.section-full::before {
  content: '';
  position: absolute; inset: 0;
  background: rgba(0,0,0,0.4);
}
.section-full > * { position: relative; z-index: 1; color: #fff; }

/* 章节标题 */
.section-label {
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--primary);
  margin-bottom: 8px;
}
.section-title {
  font-family: var(--font-display);
  font-size: 32px;
  font-weight: 800;
  letter-spacing: -0.5px;
  margin-bottom: 16px;
}
.section-desc {
  font-size: 15px;
  color: var(--muted);
  max-width: 640px;
  line-height: 1.7;
}
```

#### 卡片系统

所有卡片统一圆角 + 微阴影 + 悬停效果：

```css
.card {
  background: #fff;
  border-radius: 20px;
  padding: 28px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.04);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.08);
}
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}
```

#### 数据浮层卡片（用于预算/统计）

图片上叠加半透明数据面板，类似 Seative 的 "Total Savings" 浮层：

```css
.stat-overlay {
  position: absolute;
  bottom: 20px; right: 20px;
  background: rgba(30,41,59,0.85);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 20px 24px;
  color: #fff;
}
.stat-label {
  font-size: 12px;
  color: rgba(255,255,255,0.7);
  letter-spacing: 1px;
  text-transform: uppercase;
}
.stat-value {
  font-family: var(--font-display);
  font-size: 36px;
  font-weight: 800;
  margin: 4px 0;
}
.stat-note {
  font-size: 12px;
  color: rgba(255,255,255,0.6);
}
```

#### 行程总览表（现代无框线风格）

```css
.overview-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: #fff;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 2px 12px rgba(0,0,0,0.04);
}
.overview-table th {
  background: #f8f9fa;
  padding: 14px 20px;
  font-size: 13px;
  font-weight: 600;
  color: var(--muted);
  text-align: left;
  border-bottom: 1px solid #eee;
}
.overview-table td {
  padding: 16px 20px;
  font-size: 14px;
  border-bottom: 1px solid #f5f5f5;
}
.overview-table tr:last-child td { border-bottom: none; }
```

#### 按钮与 CTA

```css
.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 99px;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.2s;
}
.btn-primary {
  background: var(--primary);
  color: #fff;
}
.btn-primary:hover { background: color-mix(in srgb, var(--primary) 85%, #000); }
.btn-ghost {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
}
.btn-ghost:hover { background: #f5f5f5; }
```

#### 间距与留白

- 章节间距：`padding: 60px 24px`（移动端 `40px 16px`）
- 卡片间距：`gap: 24px`
- 标题到内容：`margin-bottom: 16px`
- 最大宽度：`max-width: 1200px`（内容区），`max-width: 760px`（文字阅读区）

#### 颜色运用原则

- **背景**：白色 `#fff` 和浅灰 `#fafafa` 交替，形成视觉节奏
- **主色**：仅用于标题高亮、按钮、标签，大面积使用会显得压抑
- **中性色**：`#f8f9fa` 卡片背景、`#eee` 分割线、`#64748b` 次要文字
- **强调色**：价格用红色 `#dc2626`，推荐用绿色 `#16a34a`，提醒用琥珀 `#f59e0b`

### Phase 4: 照片策略

#### 图片源优先级

按以下顺序获取照片，优先级从高到低：

1. **用户实拍** — 最高优先，直接复制到 deploy 目录
2. **小红书实拍** — 真实目的地照片，辨识度高
   - **搜索方式**：用浏览器连接器打开 `https://www.xiaohongshu.com/search_result/?keyword={目的地}+{场景关键词}&source=web_search_result_notes&type=51`
   - **筛选横版**：读取每个 `.note-item` 的 `data-width` 和 `data-height`，只选 `width > height` 的横版图
   - **进入帖子**：必须通过搜索结果页的 `a.cover` 链接（含 `xsec_token`）导航进帖子，**禁止直接拼接 `/explore/{noteId}` URL**（会被 `xsec_token` 安全验证拦截）
   - **提取图片**：帖子内 `.swiper-slide img` 的 `src` 即为 CDN 图片
   - **CDN 后缀**：
     - `!nd_dft_wlteh_webp_3` → 竖版裁切（约 1080×1440）
     - `!nd_dft_wgth_webp_3` → 横版裁切（约 1440×1080）
     - 搜索缩略图 `!nc_n_webp_mw_1` 仅约 640px，不可用于 Hero
   - **兜底规则**：如果搜索了约 20 张图仍找不到满意的横版高清图，则降级使用 Pexels/Unsplash 通用风景图
   - **注意**：小红书上横版图稀缺，多数帖子为竖版（3:4），搜索时加"航拍""全景"关键词可提高横版命中率
3. **Pexels** — 免费无水印高清，CDN 直链可用（作为小红书的兜底方案）
   - URL 模板：`https://images.pexels.com/photos/{ID}/pexels-photo-{ID}.jpeg?w=3840&q=90`
   - 搜索：`https://www.pexels.com/search/{关键词}/` 或 WebSearch `site:pexels.com {目的地英文} landscape`
4. **Unsplash** — 免费无水印，URL 直链可用
   - URL 模板：`https://images.unsplash.com/photo-{ID}?w=3840&q=85`
   - 搜索：`https://unsplash.com/s/photos/{关键词}` 或 WebSearch `site:unsplash.com {目的地英文}`
5. **Pixabay** — 免费无水印，需提取原图 URL
   - URL 模板：`https://cdn.pixabay.com/photo/{path}_1280.jpg`（改 1280 为更大尺寸）
6. **Wikimedia Commons** — 版权最干净，但需验证非缩略图
   - 搜索：`site:commons.wikimedia.org {景点英文名}`
   - 必须用原图 URL（含 `/wikipedia/commons/`），禁止 `/thumb/` 路径
   - 优先选 3000px+ 宽度的原图

#### 禁止使用的来源

- **视觉中国 / hellorfimg / zcool CDN** — 预览图带水印，禁止使用
- **携程 / 美团 / 马蜂窝 CDN** — 有 hotlink 保护，图片无法外部加载
- **百度图片 / 搜狗图片** — 来源不明、可能有水印、分辨率不稳定
- **任何带 Shutterstock / Getty / iStock 水印的图片** — 付费图库预览图

#### 图片质量标准

| 用途 | 最低分辨率 | 推荐分辨率 | 方向 |
|------|-----------|-----------|------|
| 开屏动效/Hero背景 | 1920x1080 | 3840x2160 (4K) | 横版 landscape |
| 照片画廊 | 1280x720 | 2560x1440 | 横版优先 |
| 景点卡片（Spot Card） | 800x500 | 1280x800 | 横版优先 |
| 每日画廊缩略图 | 600x400 | 800x560 | 横版 |

#### 景点卡片图片策略（重要）

景点卡片（Spot Card）**必须使用该景点的真实照片**，禁止使用 Pexels/Unsplash 等通用风景照。

**获取流程**：
1. 使用 `ImageSearch` 搜索景点中文名（如"大召无量寺""黄花沟"）
2. 从搜索结果中选择百度（bkimg.cdn.bcebos.com / gips0.baidu.com）、新浪（sinaimg.cn）、miaobi 等来源的真实景点图
3. 下载图片后用 `sips -g pixelWidth -g pixelHeight` 验证分辨率不低于 800px
4. 保存到 deploy 目录并在 HTML 中引用

**禁止的 CDN**：
- hellorfimg / zcool（视觉中国系，有水印）
- 携程 / 美团 / 马蜂窝 CDN（hotlink 保护）

**允许的 CDN**：
- 百度百科图片（bkimg.cdn.bcebos.com）
- 百度图片CDN（gips0.baidu.com 等 gips*.baidu.com）
- 新浪图片（sinaimg.cn）
- miaobi 图片（miaobi.com）

**Pexels/Unsplash 只可用于**：Hero背景、照片画廊通用风景图、每日画廊的补充图。**绝不可用于景点卡片**。

#### 水印检测

下载图片后必须验证无水印：
1. 用 `file` 命令确认是有效 JPEG/PNG
2. 用 `sips -g pixelWidth -g pixelHeight` 确认分辨率达标
3. 如果图片来自付费图库 CDN（hellorfimg、zcool 等），**默认认为有水印**，必须换源
4. Pexels/Unsplash/Pixabay 的图片**默认无水印**，可直接使用

#### 图片选择标准

- **地标辨识度**：一看就知道是这个城市/地区，不要通用风景照
- **时段多样性**：4张图覆盖白天自然 + 白天城市 + 夜景人文 + 文化地标
- **色彩协调**：照片主色调应与手册 CSS 主题色和谐
- **构图适合叠字**：主体偏中下或留天空/留白，避免中间密集导致文字看不清
- **方向正确**：Hero/开屏用横版 landscape，避免竖版 portrait 拉伸变形

### Phase 4.5: 字体策略

#### 引入方式

通过 Google Fonts CDN 加载开源中文字体，在 HTML `<head>` 中添加：
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family={FontName}:wght@{weights}&display=swap" rel="stylesheet">
```

#### 推荐字体

| 用途 | 字体名 | Google Fonts ID | 风格 | 适用场景 |
|------|--------|----------------|------|---------|
| 大标题/城市名 | 思源宋体 | `Noto+Serif+SC:wght@700;900` | 优雅衬线 | 开屏动效、Hero标题 |
| 正文/副标题 | 霞鹜文楷 | `LXGW+WenKai:wght@400;700` | 文艺楷体 | 副标题、说明文字、时间线 |
| 大标题备选 | ZCOOL XiaoWei | `ZCOOL+XiaoWei` | 文艺宋体 | 古城/文化类目的地 |
| 大标题备选 | Ma Shan Zheng | `Ma+Shan+Zheng` | 毛笔书法 | 古城/山水类目的地 |
| 正文备选 | 思源黑体 | `Noto+Sans+SC:wght@400;700` | 现代无衬线 | 都市/现代目的地 |

#### CSS 变量

```css
:root {
  --font-display: 'Noto Serif SC', 'LXGW WenKai', 'PingFang SC', serif;
  --font-body: 'LXGW WenKai', 'Noto Sans SC', 'PingFang SC', sans-serif;
}
```

根据目的地类型可调整：
- **古城/山水**：display 用 `Ma Shan Zheng` 或 `ZCOOL XiaoWei`
- **都市**：display 和 body 统一用 `Noto Sans SC`
- **草原/海岛/沙漠**：默认 Noto Serif SC + LXGW WenKai

### Phase 5: 部署

#### 本地预览
HTML写入用户桌面，用户双击用浏览器打开（CDN脚本不能在QoderWork预览中加载）。

#### GitHub Pages部署
```bash
# 1. 安装gh CLI（如未安装）
brew install gh

# 2. 登录（设备码流程，15分钟有效）
gh auth login --hostname github.com --git-protocol https --web

# 3. 配置git凭证（关键！否则push失败）
gh auth setup-git

# 4. 准备deploy目录：index.html + 所有本地图片
mkdir -p deploy && cp 手册.html deploy/index.html && cp *.png deploy/

# 5. 初始化并推送
cd deploy && git init && git config user.name "{username}" && git add -A && git commit -m "init"
gh repo create {repo-name} --public --source=. --push

# 6. 启用Pages
gh api repos/{user}/{repo}/pages -X POST \
  -f "build_type=legacy" -f "source[branch]=main" -f "source[path]=/"

# 后续更新
cp 手册.html deploy/index.html && cd deploy && git add -A && git commit -m "msg" && git push
```

### Phase 6: 迭代优化

用户会反复修改，常见操作：
- **替换照片**：用户上传图片 → 复制到Desktop+deploy → 更新HTML → push
- **调整时间**：修改timeline中的时间标签 → push
- **增删景点**：修改timeline + 照片栏 + 地图POI + 预算 → push
- **换酒店**：搜索携程高分替代 → 更新卡片 + checklist → push
- **换航班/车次**：重新搜索大交通 → 更新卡片 + 价格 + 预算表 → push
- **调日期导致大交通变化**：重新查询新日期航班/车次 → 替换大交通方案区域 + 联动更新预算 → push
- **加风险提示**：在优劣分析或alert-box中补充 → push

## 关键约束

- 单文件HTML，所有CSS内联在`<style>`中
- 最大宽度760px内容区，移动端友好
- 不使用emoji除非用户要求
- 日期星期必须用代码验证（python datetime），不要靠猜
- 酒店价格用携程实时查询，不要估算
- 车程时间必须搜索验证，不要从距离推算
- 大交通信息（航班号/车次号、起降/到发时间、价格）必须从搜索结果提取，不可编造
- 机票/火车票价格为实时参考价，必须在页面中标注"以实际预订/购票为准"
- 每顿饭不同菜系，避免连续吃同类
- 禁止使用付费图库预览图（hellorfimg/zcool/Shutterstock），默认有水印
- 所有下载的图片必须用 sips 验证分辨率，Hero 背景不低于 1920px 宽
- 开屏动效和 Hero 标题必须用 --font-display 字体，不用系统默认黑体
- 不使用打字机/逐字弹出等机械感动效，优先 blur dissolve + staggered delay
- 开屏底图使用慢推镜头（scale 1.15→1.0 + opacity 渐显），不使用灰度→彩色滤镜变化
- 小红书图片优先，横版图稀缺时搜"航拍""全景"提高命中率，20张仍不满意则降级 Pexels/Unsplash
- 内容区使用 Phase 3.5 的现代简约设计系统（圆角20px卡片 + 微阴影 + 数据浮层 + 无框线表格），不使用传统边框和生硬分割
- 景点卡片（Spot Card）图片必须使用 ImageSearch 搜索中文景点名获取真实景点照片，禁止使用 Pexels/Unsplash 通用风景照做景点图
- 预算表中的大交通行必须引用具体航班号/车次和对应价格，总额必须与明细加总一致
- 租车自驾时，预算表必须包含油费估算（基于实际公里数+油耗+油价），并考虑高速费和停车费
- 酒店卡片必须包含推荐理由段落（2-3句），hotelId 从携程搜索获取不可编造
- 侧边导航栏在宽屏（≥1441px）显示为固定左侧目录，内容区 margin-left: 220px 避免遮挡
- 每个行程章节（住宿/机票/预算/清单）必须有 section id，供侧边导航锚点跳转
