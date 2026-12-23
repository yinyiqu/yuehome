<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { apps as linkApps, site } from './data/site.js'

/* ---------- 主题 ---------- */
const theme = ref(document.documentElement.dataset.theme || 'dark')
function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  document.documentElement.dataset.theme = theme.value
  try { localStorage.setItem('yuetool-theme', theme.value) } catch (e) {}
  const meta = document.querySelector('meta[name="theme-color"]')
  if (meta) meta.setAttribute('content', theme.value === 'light' ? '#f4f1ea' : '#08080c')
}

/* ---------- 时钟与颜文字 ---------- */
const now = ref(new Date())
let clockTimer = null
const FACES = ['( o o )', '( ^ ^ )', '( - - ) z', '( > < )', '( o.o )', '( ^o^ )', '( u u )', '( * * )']
const face = ref(FACES[0])
let faceIdx = 0
const facePop = ref(0)
function nextFace() {
  faceIdx = (faceIdx + 1) % FACES.length
  face.value = FACES[faceIdx]
  facePop.value++
}
let faceTimer = null

const pad = (n) => String(n).padStart(2, '0')
const timeText = computed(() => `${pad(now.value.getHours())}:${pad(now.value.getMinutes())}`)
const secText = computed(() => pad(now.value.getSeconds()))
const lunarText = computed(() => {
  try {
    const parts = new Intl.DateTimeFormat('zh-CN-u-ca-chinese', { month: 'long', day: 'numeric' }).formatToParts(now.value)
    const monthRaw = parts.find((x) => x.type === 'month')?.value || ''
    const dayNum = parseInt(parts.find((x) => x.type === 'day')?.value || '0', 10)
    const months = { '一月': '正月', '十一月': '冬月', '十二月': '腊月' }
    const month = months[monthRaw] || monthRaw
    const dayNames = ['初一','初二','初三','初四','初五','初六','初七','初八','初九','初十','十一','十二','十三','十四','十五','十六','十七','十八','十九','二十','廿一','廿二','廿三','廿四','廿五','廿六','廿七','廿八','廿九','三十']
    return '农历' + month + (dayNames[dayNum - 1] || '')
  } catch { return '' }
})
const dateText = computed(() => {
  const d = now.value
  const week = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'][d.getDay()]
  return `${d.getMonth() + 1}月${d.getDate()}日 ${week}`
})
/* 节日小字：按日历来，当天是节气或节假日才在时钟下显示，没有就不显示。
   节气日期经 sxtwl 核实（2026-2035）；农历节日用 Intl 中国历月日匹配。 */
const JIEQI = {
  2026: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-18': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-5': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-5': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-7': '立秋', '8-23': '处暑', '9-7': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' },
  2027: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-19': '雨水', '3-6': '惊蛰', '3-21': '春分', '4-5': '清明', '4-20': '谷雨', '5-6': '立夏', '5-21': '小满', '6-6': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-8': '立秋', '8-23': '处暑', '9-8': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' },
  2028: { '1-6': '小寒', '1-20': '大寒', '2-4': '立春', '2-19': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-4': '清明', '4-19': '谷雨', '5-5': '立夏', '5-20': '小满', '6-5': '芒种', '6-21': '夏至', '7-6': '小暑', '7-22': '大暑', '8-7': '立秋', '8-22': '处暑', '9-7': '白露', '9-22': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-6': '大雪', '12-21': '冬至' },
  2029: { '1-5': '小寒', '1-20': '大寒', '2-3': '立春', '2-18': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-4': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-5': '芒种', '6-21': '夏至', '7-7': '小暑', '7-22': '大暑', '8-7': '立秋', '8-23': '处暑', '9-7': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-21': '冬至' },
  2030: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-18': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-5': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-5': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-7': '立秋', '8-23': '处暑', '9-7': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' },
  2031: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-19': '雨水', '3-6': '惊蛰', '3-21': '春分', '4-5': '清明', '4-20': '谷雨', '5-6': '立夏', '5-21': '小满', '6-6': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-8': '立秋', '8-23': '处暑', '9-8': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' },
  2032: { '1-6': '小寒', '1-20': '大寒', '2-4': '立春', '2-19': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-4': '清明', '4-19': '谷雨', '5-5': '立夏', '5-20': '小满', '6-5': '芒种', '6-21': '夏至', '7-6': '小暑', '7-22': '大暑', '8-7': '立秋', '8-22': '处暑', '9-7': '白露', '9-22': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-6': '大雪', '12-21': '冬至' },
  2033: { '1-5': '小寒', '1-20': '大寒', '2-3': '立春', '2-18': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-4': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-5': '芒种', '6-21': '夏至', '7-7': '小暑', '7-22': '大暑', '8-7': '立秋', '8-23': '处暑', '9-7': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-21': '冬至' },
  2034: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-18': '雨水', '3-5': '惊蛰', '3-20': '春分', '4-5': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-5': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-7': '立秋', '8-23': '处暑', '9-7': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' },
  2035: { '1-5': '小寒', '1-20': '大寒', '2-4': '立春', '2-19': '雨水', '3-6': '惊蛰', '3-21': '春分', '4-5': '清明', '4-20': '谷雨', '5-5': '立夏', '5-21': '小满', '6-6': '芒种', '6-21': '夏至', '7-7': '小暑', '7-23': '大暑', '8-7': '立秋', '8-23': '处暑', '9-8': '白露', '9-23': '秋分', '10-8': '寒露', '10-23': '霜降', '11-7': '立冬', '11-22': '小雪', '12-7': '大雪', '12-22': '冬至' }
}
const SOLAR_FEST = { '1-1': '元旦', '2-14': '情人节', '3-8': '妇女节', '3-12': '植树节', '4-1': '愚人节', '5-1': '劳动节', '5-4': '青年节', '6-1': '儿童节', '7-1': '建党节', '8-1': '建军节', '9-10': '教师节', '10-1': '国庆节', '12-24': '平安夜', '12-25': '圣诞节', '12-31': '跨年夜' }
const LUNAR_FEST = { '1-1': '春节', '1-15': '元宵节', '2-2': '龙抬头', '5-5': '端午节', '7-7': '七夕节', '7-15': '中元节', '8-15': '中秋节', '9-9': '重阳节', '12-8': '腊八节', '12-23': '小年', '12-24': '小年' }
const festivalText = computed(() => {
  const d = now.value
  const key = `${d.getMonth() + 1}-${d.getDate()}`
  const names = []
  const jq = JIEQI[d.getFullYear()]?.[key]
  if (jq) names.push(jq)
  try {
    const parts = new Intl.DateTimeFormat('zh-CN-u-ca-chinese', { month: 'numeric', day: 'numeric' }).formatToParts(d)
    const lm = parseInt(parts.find((x) => x.type === 'month')?.value || '0', 10)
    const ld = parseInt(parts.find((x) => x.type === 'day')?.value || '0', 10)
    const lf = LUNAR_FEST[`${lm}-${ld}`]
    if (lf) names.push(lf)
    const tmr = new Date(d.getFullYear(), d.getMonth(), d.getDate() + 1)
    const tp = new Intl.DateTimeFormat('zh-CN-u-ca-chinese', { month: 'numeric', day: 'numeric' }).formatToParts(tmr)
    if (parseInt(tp.find((x) => x.type === 'month')?.value || '0', 10) === 1 && parseInt(tp.find((x) => x.type === 'day')?.value || '0', 10) === 1) names.push('除夕')
  } catch {}
  if (SOLAR_FEST[key]) names.push(SOLAR_FEST[key])
  return names.length ? `今日${names.join(' · ')}` : ''
})
const greeting = computed(() => {
  const h = now.value.getHours()
  if (h < 6) return '夜深了'
  if (h < 11) return '早上好'
  if (h < 14) return '中午好'
  if (h < 18) return '下午好'
  return '晚上好'
})

/* ---------- 应用清单 ---------- */
const miniApps = [
  { id: 'calendar', name: '日历', en: 'Calendar', tag: '小工具', desc: '看看今天几号、这个月长什么样。', emoji: '📅', hue: 8, kind: 'mini' },
  { id: 'notes', name: '便签', en: 'Notes', tag: '小工具', desc: '随手记一笔，存在这台设备上。', emoji: '📝', hue: 48, kind: 'mini' },
  { id: 'eat', name: '今天吃点啥', en: 'Eat What', tag: '趣味', desc: '纠结的时候，让它替你选。', emoji: '🍜', hue: 24, kind: 'mini' },
  { id: 'fortune', name: '幸运签', en: 'Fortune', tag: '趣味', desc: '抽一支签，看看今天的运气。', emoji: '🎋', hue: 140, kind: 'mini' }
]
const allApps = computed(() => [
  ...linkApps.map((a) => ({ ...a, kind: a.url && !/^https?:\/\//.test(a.url) ? 'frame' : 'link' })),
  ...miniApps
])
const dockApps = computed(() => allApps.value)

/* ---------- 窗口管理 ---------- */
const windows = ref([])
let zTop = 10
let winSeq = 0
const isMobile = () => window.innerWidth < 720

function openApp(app) {
  if (app.kind === 'link') {
    window.open(app.url, '_blank', 'noopener')
    return
  }
  const exist = windows.value.find((w) => w.appId === app.id)
  if (exist) { focusWin(exist); return }
  const w = reactive({
    key: ++winSeq,
    appId: app.id,
    app,
    x: isMobile() ? 8 : 120 + (windows.value.length % 5) * 36,
    y: isMobile() ? 56 : 90 + (windows.value.length % 5) * 30,
    w: isMobile() ? window.innerWidth - 16 : 560,
    h: isMobile() ? Math.min(window.innerHeight - 170, 560) : 440,
    z: ++zTop,
    max: false
  })
  windows.value.push(w)
  launchpad.value = false
}
function focusWin(w) { w.z = ++zTop }
function closeWin(w) { windows.value = windows.value.filter((x) => x !== w) }
function closeAll() { windows.value = []; menuOpen.value = false }
function toggleMax(w) { w.max = !w.max; focusWin(w) }
/* 窗口右上角按键：有对应网站的（站内 iframe 应用）改为新标签页打开该网站；
   日历/便签等站内小应用没有对应网站，保留放大/还原。 */
function expandWin(w) {
  if (w.app.url) { window.open(w.app.url, '_blank', 'noopener'); return }
  toggleMax(w)
}
const runningIds = computed(() => new Set(windows.value.map((w) => w.appId)))

let drag = null
function startDrag(event, w) {
  if (w.max || event.target.closest('.win-controls')) return
  focusWin(w)
  const p = event.touches ? event.touches[0] : event
  drag = { w, dx: p.clientX - w.x, dy: p.clientY - w.y }
  window.addEventListener('mousemove', onDrag)
  window.addEventListener('mouseup', endDrag)
  window.addEventListener('touchmove', onDrag, { passive: false })
  window.addEventListener('touchend', endDrag)
}
function onDrag(event) {
  if (!drag) return
  event.preventDefault()
  const p = event.touches ? event.touches[0] : event
  drag.w.x = Math.min(Math.max(p.clientX - drag.dx, -drag.w.w + 90), window.innerWidth - 70)
  drag.w.y = Math.min(Math.max(p.clientY - drag.dy, 34), window.innerHeight - 90)
}
function endDrag() {
  drag = null
  window.removeEventListener('mousemove', onDrag)
  window.removeEventListener('mouseup', endDrag)
  window.removeEventListener('touchmove', onDrag)
  window.removeEventListener('touchend', endDrag)
}

/* ---------- 菜单与启动台 ---------- */
const menuOpen = ref(false)
const launchpad = ref(false)
const query = ref('')
const filtered = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return allApps.value
  return allApps.value.filter((a) => [a.name, a.en, a.tag, a.desc].join(' ').toLowerCase().includes(q))
})
function onKeydown(e) {
  if (e.key === 'Escape') { launchpad.value = false; menuOpen.value = false }
}
function resetDesktop() {
  closeAll()
  launchpad.value = false
  menuOpen.value = false
  nextFace()
}

/* ---------- 小应用：日历 ---------- */
const calCursor = ref(new Date(now.value.getFullYear(), now.value.getMonth(), 1))
const calCells = computed(() => {
  const y = calCursor.value.getFullYear()
  const m = calCursor.value.getMonth()
  const first = new Date(y, m, 1)
  const startDay = (first.getDay() + 6) % 7
  const days = new Date(y, m + 1, 0).getDate()
  const cells = []
  for (let i = 0; i < startDay; i++) cells.push(null)
  for (let d = 1; d <= days; d++) cells.push(d)
  return cells
})
const isToday = (d) => d && now.value.getFullYear() === calCursor.value.getFullYear() &&
  now.value.getMonth() === calCursor.value.getMonth() && now.value.getDate() === d
function moveMonth(n) {
  calCursor.value = new Date(calCursor.value.getFullYear(), calCursor.value.getMonth() + n, 1)
}

/* ---------- 小应用：便签 ---------- */
const note = ref('')
try { note.value = localStorage.getItem('yuehome-note') || '' } catch (e) {}
function saveNote() {
  try { localStorage.setItem('yuehome-note', note.value) } catch (e) {}
}

/* ---------- 小应用：吃点啥 / 幸运签 ---------- */
const FOODS = ['黄焖鸡米饭', '兰州拉面', '沙县小吃', '麻辣烫', '寿司', '汉堡', '饺子', '螺蛳粉', '盖浇饭', '轻食沙拉', '火锅', '烧烤', '粥配小菜', '意面', '咖喱饭', '煎饼果子']
const eatResult = ref('点一下，替你决定')
const eating = ref(false)
function pickFood() {
  if (eating.value) return
  eating.value = true
  let n = 0
  const t = setInterval(() => {
    eatResult.value = FOODS[Math.floor(Math.random() * FOODS.length)]
    if (++n > 14) { clearInterval(t); eating.value = false }
  }, 70)
}
const SIGNS = [
  ['上上签', '诸事顺遂，心想事成。'],
  ['上签', '贵人相助，宜主动一点。'],
  ['中签', '稳扎稳打，不急不躁。'],
  ['中签', '小有波折，终能化解。'],
  ['下签', '今日宜躺平，忌冲动消费。'],
  ['上签', '灵感迸发，适合动手做点东西。'],
  ['中签', '旧友有信，留意消息。']
]
const sign = ref(null)
function drawSign() { sign.value = SIGNS[Math.floor(Math.random() * SIGNS.length)] }

onMounted(() => {
  clockTimer = setInterval(() => { now.value = new Date() }, 1000)
  faceTimer = setInterval(nextFace, 6000)
  window.addEventListener('keydown', onKeydown)
})
onBeforeUnmount(() => {
  clearInterval(clockTimer)
  clearInterval(faceTimer)
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <div class="desktop" @click="menuOpen = false">
    <!-- 壁纸层 -->
    <div class="wallpaper" aria-hidden="true"></div>

    <!-- 顶部菜单栏 -->
    <header class="menubar" @click.stop>
      <div class="menu-left">
        <button class="menu-brand" @click="menuOpen = !menuOpen">
          <span class="brand-face">{{ face }}</span>
          <strong>{{ site.name }}</strong>
        </button>
        <div v-if="menuOpen" class="menu-drop">
          <button @click="launchpad = true; menuOpen = false">启动台</button>
          <button @click="closeAll">关闭全部窗口</button>
          <button @click="resetDesktop">重置桌面</button>
          <hr />
          <button @click="toggleTheme">切换到{{ theme === 'dark' ? '浅色' : '深色' }}主题</button>
        </div>
        <span class="menu-hint">{{ greeting }}，主人</span>
      </div>
      <div class="menu-right">
        <button class="icon-btn" :title="theme === 'dark' ? '浅色主题' : '深色主题'" @click="toggleTheme">
          {{ theme === 'dark' ? '☀️' : '🌙' }}
        </button>
        <button class="menu-date" @click="openApp(miniApps[0])">{{ dateText }}</button>
        <span class="menu-clock">{{ timeText }}<small>:{{ secText }}</small></span>
      </div>
    </header>

    <!-- 中央时钟 -->
    <section class="hero" aria-hidden="true">
      <button class="hero-face" title="点一下换表情" @click="nextFace"><span :key="facePop" class="face-pop">{{ face }}</span></button>
      <div class="hero-clock">{{ timeText }}</div>
      <div class="hero-date">{{ dateText }} · {{ lunarText }}<template v-if="festivalText"> · {{ festivalText }}</template></div>
    </section>


    <!-- 窗口 -->
    <section
      v-for="w in windows"
      :key="w.key"
      class="window"
      :class="{ max: w.max }"
      :style="w.max ? { zIndex: w.z } : { left: w.x + 'px', top: w.y + 'px', width: w.w + 'px', height: w.h + 'px', zIndex: w.z }"
      @mousedown="focusWin(w)"
    >
      <div class="titlebar" @mousedown="startDrag($event, w)" @touchstart="startDrag($event, w)" @dblclick="toggleMax(w)">
        <span class="win-title">{{ w.app.emoji }} {{ w.app.name }}</span>
        <span class="win-spacer"></span>
        <span class="win-controls" @mousedown.stop @touchstart.stop @dblclick.stop>
          <button class="ctl-btn" :title="w.app.url ? '在新标签页打开' : (w.max ? '还原' : '放大')" :aria-label="w.app.url ? '在新标签页打开对应网站' : (w.max ? '还原窗口' : '放大窗口')" @click.stop="expandWin(w)">{{ w.app.url ? '↗' : (w.max ? '⤡' : '⤢') }}</button>
          <button class="ctl-btn close" title="关闭" aria-label="关闭窗口" @click.stop="closeWin(w)">✕</button>
        </span>
      </div>
      <div class="win-body">
        <iframe v-if="w.app.kind === 'frame'" :src="w.app.url" :title="w.app.name" class="win-frame"></iframe>

        <div v-else-if="w.appId === 'calendar'" class="mini cal">
          <div class="cal-head">
            <button @click="moveMonth(-1)">‹</button>
            <strong>{{ calCursor.getFullYear() }} 年 {{ calCursor.getMonth() + 1 }} 月</strong>
            <button @click="moveMonth(1)">›</button>
          </div>
          <div class="cal-grid cal-week"><span v-for="d in ['一','二','三','四','五','六','日']" :key="d">{{ d }}</span></div>
          <div class="cal-grid">
            <span v-for="(d, i) in calCells" :key="i" :class="{ today: isToday(d), empty: !d }">{{ d || '' }}</span>
          </div>
          <p class="mini-note">今天是 {{ dateText }}，{{ lunarText }}<template v-if="festivalText">，{{ festivalText }}</template></p>
        </div>

        <div v-else-if="w.appId === 'notes'" class="mini">
          <textarea v-model="note" class="note-area" placeholder="随手记一笔……" @input="saveNote"></textarea>
          <p class="mini-note">自动保存在这台设备的浏览器里。</p>
        </div>

        <div v-else-if="w.appId === 'eat'" class="mini center">
          <div class="big-result">{{ eatResult }}</div>
          <button class="pill-btn" :disabled="eating" @click="pickFood">{{ eating ? '选ing…' : '就它了？再选一次' }}</button>
        </div>

        <div v-else-if="w.appId === 'fortune'" class="mini center">
          <template v-if="sign">
            <div class="big-result">{{ sign[0] }}</div>
            <p class="sign-text">{{ sign[1] }}</p>
          </template>
          <p v-else class="sign-text">心里想着一件事，再抽签。</p>
          <button class="pill-btn" @click="drawSign">{{ sign ? '再抽一支' : '抽签' }}</button>
        </div>
      </div>
    </section>

    <!-- 启动台 -->
    <div v-if="launchpad" class="launchpad" @click.self="launchpad = false">
      <input v-model="query" class="launch-search" placeholder="搜索应用…" autofocus />
      <div class="launch-grid">
        <button v-for="app in filtered" :key="app.id" class="launch-icon" @click="openApp(app)">
          <span class="app-tile big" :style="{ '--hue': app.hue }">
            <img v-if="app.icon" :src="app.icon" :alt="app.name" />
            <template v-else>{{ app.emoji || '✦' }}</template>
          </span>
          <span class="desk-label">{{ app.name }}</span>
          <small>{{ app.tag }}</small>
        </button>
        <p v-if="!filtered.length" class="launch-empty">没有找到这个应用</p>
      </div>
    </div>

    <!-- Dock -->
    <footer class="dock-wrap">
      <nav class="dock" aria-label="Dock">
        <button class="dock-item" title="启动台" @click="launchpad = !launchpad">
          <span class="app-tile dock-tile launch-tile">▦</span>
        </button>
        <span class="dock-sep"></span>
        <button v-for="app in dockApps" :key="app.id" class="dock-item" :title="app.name" @click="openApp(app)">
          <span class="app-tile dock-tile" :style="{ '--hue': app.hue }">
            <img v-if="app.icon" :src="app.icon" :alt="app.name" />
            <template v-else>{{ app.emoji || '✦' }}</template>
          </span>
          <span v-if="runningIds.has(app.id)" class="running-dot"></span>
        </button>
      </nav>
    </footer>
  </div>
</template>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
html, body, #app { height: 100%; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  overflow: hidden;
  -webkit-font-smoothing: antialiased;
}
button { font: inherit; background: none; border: none; cursor: pointer; color: inherit; }

.desktop {
  position: relative; height: 100dvh; width: 100vw; overflow: hidden;
  --ink: #f2f0ea; --ink-dim: rgba(242,240,234,.65);
  --glass: rgba(255,255,255,.14); --glass-strong: rgba(40,40,55,.55);
  --line: rgba(255,255,255,.35); --shadow: 0 24px 60px rgba(0,0,0,.45);
  color: var(--ink);
}
html[data-theme="light"] .desktop {
  --ink: #26241f; --ink-dim: rgba(38,36,31,.6);
  --glass: rgba(255,255,255,.32); --glass-strong: rgba(255,255,255,.55);
  --line: rgba(255,255,255,.65); --shadow: 0 24px 60px rgba(90,80,60,.25);
}
.wallpaper {
  position: absolute; inset: 0;
  background:
    radial-gradient(60% 50% at 20% 15%, rgba(120,90,220,.5), transparent 70%),
    radial-gradient(55% 45% at 85% 20%, rgba(60,160,220,.45), transparent 70%),
    radial-gradient(70% 60% at 50% 95%, rgba(230,120,160,.35), transparent 70%),
    linear-gradient(160deg, #1b1b2e, #0d0d18);
  animation: drift 26s ease-in-out infinite alternate;
}
html[data-theme="light"] .wallpaper {
  background:
    radial-gradient(60% 50% at 20% 15%, rgba(190,170,255,.55), transparent 70%),
    radial-gradient(55% 45% at 85% 20%, rgba(160,215,255,.6), transparent 70%),
    radial-gradient(70% 60% at 50% 95%, rgba(255,200,215,.55), transparent 70%),
    linear-gradient(160deg, #f8f3ea, #e9e2f2);
  animation: drift 26s ease-in-out infinite alternate;
}
.wallpaper::after {
  content: ""; position: absolute; inset: 0;
  background-image:
    linear-gradient(var(--line) 1px, transparent 1px),
    linear-gradient(90deg, var(--line) 1px, transparent 1px);
  background-size: 44px 44px; opacity: .35;
  mask-image: radial-gradient(80% 70% at 50% 45%, #000 30%, transparent 100%);
}

/* 菜单栏 */
.menubar {
  position: absolute; top: 10px; left: 12px; right: 12px; height: 40px; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 16px; font-size: 13px;
  background: var(--glass); backdrop-filter: blur(24px) saturate(1.8);
  border: 1px solid var(--line); border-radius: 999px; box-shadow: inset 0 1px 0 rgba(255,255,255,.55), inset 0 -1px 0 rgba(255,255,255,.12), inset 1px 0 0 rgba(255,255,255,.18), var(--shadow);
}
.menu-left, .menu-right { display: flex; align-items: center; gap: 14px; position: relative; }
.menu-brand { display: flex; align-items: center; gap: 8px; padding: 3px 8px; border-radius: 6px; }
.menu-brand:hover { background: var(--line); }
.brand-face { font-size: 12px; opacity: .85; }
.menu-hint { color: var(--ink-dim); }
.menu-drop {
  position: absolute; top: 48px; left: 0; min-width: 190px; padding: 6px;
  background: var(--glass-strong); backdrop-filter: blur(22px);
  border: 1px solid var(--line); border-radius: 20px; box-shadow: inset 0 1px 0 rgba(255,255,255,.55), inset 0 -1px 0 rgba(255,255,255,.12), inset 1px 0 0 rgba(255,255,255,.18), var(--shadow);
  display: flex; flex-direction: column; z-index: 120;
}
.menu-drop button { text-align: left; padding: 7px 10px; border-radius: 7px; font-size: 13px; }
.menu-drop button:hover { background: rgba(90,140,255,.35); }
.menu-drop hr { border: none; border-top: 1px solid var(--line); margin: 5px 4px; }
.icon-btn { font-size: 15px; padding: 2px 6px; border-radius: 6px; }
.icon-btn:hover, .menu-date:hover { background: var(--line); }
.menu-date { padding: 3px 8px; border-radius: 6px; }
.menu-clock { font-variant-numeric: tabular-nums; font-weight: 600; }
.menu-clock small { opacity: .6; font-weight: 400; }

/* 中央时钟 */
.hero {
  position: absolute; top: 12%; left: 0; right: 0; text-align: center;
  pointer-events: none; user-select: none; z-index: 1;
}
.hero-face { font-size: clamp(26px, 4vw, 40px); letter-spacing: .1em; opacity: .9; }
.hero-clock {
  font-size: clamp(72px, 13vw, 148px); font-weight: 200; line-height: 1.05;
  letter-spacing: .02em; font-variant-numeric: tabular-nums;
  text-shadow: 0 6px 40px rgba(0,0,0,.25);
}
.hero-date { color: var(--ink-dim); font-size: 15px; letter-spacing: .2em; }

/* 桌面图标 */
.desk-icons {
  position: absolute; top: 52px; right: 14px; z-index: 2;
  display: grid; grid-template-columns: repeat(2, 84px); gap: 10px 6px;
}
.desk-icon, .launch-icon {
  display: flex; flex-direction: column; align-items: center; gap: 5px;
  padding: 8px 2px; border-radius: 14px;
}
.desk-icon:hover { background: var(--glass); }
.app-tile {
  width: 54px; height: 54px; border-radius: 16px; display: grid; place-items: center;
  font-size: 27px; color: #fff; overflow: hidden;
  background: linear-gradient(145deg, hsl(var(--hue, 220) 75% 62%), hsl(calc(var(--hue, 220) + 40) 70% 45%));
  box-shadow: 0 10px 24px rgba(0,0,0,.25), inset 0 1.5px 0 rgba(255,255,255,.65), inset 0 -8px 14px rgba(255,255,255,.18);
}
.app-tile img { width: 100%; height: 100%; object-fit: cover; }
.app-tile.big { width: 68px; height: 68px; font-size: 34px; border-radius: 18px; }
.desk-label { font-size: 12px; text-shadow: 0 1px 6px rgba(0,0,0,.35); }
html[data-theme="light"] .desk-label { text-shadow: 0 1px 6px rgba(255,255,255,.6); }

/* 窗口 */
.window {
  position: absolute; display: flex; flex-direction: column; overflow: hidden;
  background: var(--glass-strong); backdrop-filter: blur(30px) saturate(1.8);
  border: 1px solid var(--line); border-radius: 28px; box-shadow: inset 0 1px 0 rgba(255,255,255,.55), inset 0 -1px 0 rgba(255,255,255,.12), inset 1px 0 0 rgba(255,255,255,.18), var(--shadow);
  animation: win-in .22s ease;
}
@keyframes win-in { from { opacity: 0; transform: scale(.96) translateY(8px); } }
.window.max { left: 12px; right: 12px; top: 60px; bottom: 116px; width: auto; height: auto; }
.titlebar {
  height: 40px; flex: none; display: flex; align-items: center; gap: 10px;
  padding: 0 12px; cursor: grab; user-select: none; touch-action: none;
  border-bottom: 1px solid var(--line);
}
.titlebar:active { cursor: grabbing; }
.traffic { display: flex; gap: 8px; }
.dot { width: 13px; height: 13px; border-radius: 50%; box-shadow: inset 0 0 0 1px rgba(0,0,0,.15); }
.dot.red { background: #ff5f57; } .dot.yellow { background: #febc2e; } .dot.green { background: #28c840; }
.win-title { font-size: 13px; font-weight: 600; }
.win-spacer { flex: 1; }
.win-body { flex: 1; overflow: auto; }
.win-frame { width: 100%; height: 100%; border: none; background: #fff; }

/* 小应用 */
.mini { padding: 20px; height: 100%; display: flex; flex-direction: column; }
.mini.center { align-items: center; justify-content: center; gap: 20px; text-align: center; }
.mini-note { color: var(--ink-dim); font-size: 12px; margin-top: 12px; }
.big-result { font-size: 40px; font-weight: 700; }
.sign-text { color: var(--ink-dim); font-size: 16px; }
.pill-btn {
  padding: 10px 26px; border-radius: 999px; font-size: 15px; font-weight: 600; color: #fff;
  background: linear-gradient(145deg, #6a8dff, #9a6aff);
  box-shadow: 0 8px 22px rgba(100,110,255,.4);
}
.pill-btn:disabled { opacity: .6; }
.note-area {
  flex: 1; resize: none; border: 1px solid var(--line); border-radius: 12px;
  background: transparent; color: inherit; padding: 14px; font: inherit; font-size: 15px; line-height: 1.7;
}
.cal-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
.cal-head button { font-size: 22px; padding: 2px 12px; border-radius: 8px; }
.cal-head button:hover { background: var(--line); }
.cal-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 4px; text-align: center; }
.cal-grid span { padding: 9px 0; border-radius: 10px; font-variant-numeric: tabular-nums; }
.cal-week span { color: var(--ink-dim); font-size: 12px; padding: 4px 0; }
.cal-grid .today { background: #ff5f57; color: #fff; font-weight: 700; }

/* 启动台 */
.launchpad {
  position: absolute; inset: 0; z-index: 90; overflow: auto;
  background: var(--glass); backdrop-filter: blur(36px) saturate(1.9);
  padding: 70px 24px 130px; animation: win-in .2s ease;
}
.launch-search {
  display: block; margin: 0 auto 34px; width: min(340px, 86vw);
  padding: 11px 20px; border-radius: 999px; border: 1px solid var(--line);
  background: var(--glass-strong); color: inherit; font-size: 15px; text-align: center; outline: none;
}
.launch-grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(104px, 1fr));
  gap: 18px 8px; max-width: 860px; margin: 0 auto;
}
.launch-icon small { color: var(--ink-dim); font-size: 11px; }
.launch-icon:hover .app-tile { transform: scale(1.07); }
.launch-icon .app-tile { transition: transform .18s ease; }
.launch-empty { grid-column: 1 / -1; text-align: center; color: var(--ink-dim); }

/* Dock */
.dock-wrap {
  position: absolute; left: 0; right: 0; bottom: 10px; z-index: 80;
  display: flex; flex-direction: column; align-items: center; gap: 4px; pointer-events: none;
}
.dock {
  pointer-events: auto; display: flex; align-items: flex-end; gap: 6px;
  padding: 10px 12px; border-radius: 32px;
  background: var(--glass); backdrop-filter: blur(28px) saturate(1.9);
  border: 1px solid var(--line); box-shadow: inset 0 1px 0 rgba(255,255,255,.55), inset 0 -1px 0 rgba(255,255,255,.12), inset 1px 0 0 rgba(255,255,255,.18), var(--shadow);
  max-width: 96vw; overflow-x: auto; scrollbar-width: none;
}
.dock::-webkit-scrollbar { display: none; }
.dock-item { position: relative; display: flex; flex-direction: column; align-items: center; }
.dock-tile { width: 50px; height: 50px; font-size: 25px; transition: transform .18s ease; }
.dock-item:hover .dock-tile { transform: translateY(-8px) scale(1.18); }
.launch-tile { background: linear-gradient(145deg, #8e9eab, #5b6b7a); }
.dock-label {
  position: absolute; bottom: calc(100% + 12px); white-space: nowrap; font-size: 12px;
  padding: 4px 10px; border-radius: 999px; background: var(--glass-strong); backdrop-filter: blur(20px) saturate(1.8);
  border: 1px solid var(--line); opacity: 0; pointer-events: none; transition: opacity .15s;
}
.dock-item:hover .dock-label { opacity: 1; }
.dock-sep { width: 1px; align-self: stretch; margin: 4px 2px; background: var(--line); }
.running-dot {
  position: absolute; bottom: -5px; width: 4px; height: 4px; border-radius: 50%;
  background: var(--ink); opacity: .8;
}
.foot-note { font-size: 11px; color: var(--ink-dim); letter-spacing: .12em; }

@media (max-width: 720px) {
  .menu-hint { display: none; }
  .hero { top: 9%; }
  .app-tile { width: 52px; height: 52px; }
  .dock-tile { width: 44px; height: 44px; font-size: 22px; }
}
@keyframes drift { from { transform: scale(1) translate(0,0); } to { transform: scale(1.12) translate(-1.5%, 1.5%); } }
.dock { scroll-snap-type: x proximity; }
.dock-item { scroll-snap-align: center; flex: none; }
@media (max-width: 720px) {
  .menubar { left: 8px; right: 8px; top: calc(8px + env(safe-area-inset-top)); padding: 0 12px; }
  .brand-face, .menu-date { display: none; }
  .hero { top: 14%; }
  .hero-clock { font-size: clamp(64px, 22vw, 96px); }
  .dock-wrap { bottom: calc(8px + env(safe-area-inset-bottom)); }
  .dock { max-width: calc(100vw - 16px); border-radius: 28px; padding: 8px 10px; }
  .window { border-radius: 24px; }
  .window.max { left: 8px; right: 8px; top: calc(56px + env(safe-area-inset-top)); bottom: 104px; }
  .launchpad { padding: 76px 16px 120px; }
  .launch-grid { grid-template-columns: repeat(4, 1fr); }
  .app-tile.big { width: 58px; height: 58px; font-size: 29px; }
}
@media (hover: none) { .dock-item:hover .dock-tile { transform: none; } .dock-label { display: none; } }

/* iOS 打磨 */
.hero-face { pointer-events: auto; cursor: pointer; padding: 6px 18px; border-radius: 999px; transition: transform .15s ease, background .2s ease; }
.hero-face:hover { background: var(--glass); backdrop-filter: blur(18px) saturate(1.8); }
.hero-face:active { transform: scale(.92); }
.face-pop { display: inline-block; animation: face-pop .35s cubic-bezier(.34,1.56,.64,1); }
@keyframes face-pop { 0% { transform: scale(.6) rotate(-4deg); opacity: .3; } 100% { transform: scale(1) rotate(0); opacity: 1; } }
.hero { pointer-events: none; }
.win-controls { display: flex; gap: 8px; flex: none; }
.ctl-btn {
  width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center;
  font-size: 15px; font-weight: 600; color: var(--ink);
  background: var(--glass); border: 1px solid var(--line);
  backdrop-filter: blur(18px) saturate(1.8);
  box-shadow: inset 0 1px 0 rgba(255,255,255,.55), 0 4px 12px rgba(0,0,0,.15);
  transition: transform .15s ease, background .2s ease;
}
.ctl-btn:hover { transform: scale(1.1); }
.ctl-btn:active { transform: scale(.9); }
.ctl-btn.close:hover { background: rgba(255,59,48,.85); color: #fff; }
.titlebar { height: 48px; padding: 0 10px 0 16px; }
.window { animation: win-in .38s cubic-bezier(.32,1.25,.45,1); transform-origin: 50% 100%; transition: left .3s ease, top .3s ease, width .3s ease, height .3s ease; }
@keyframes win-in { from { opacity: 0; transform: scale(.82) translateY(46px); } }
.dock-item:active .dock-tile { transform: scale(.88); }
.launch-icon:active .app-tile { transform: scale(.9); }
button:focus-visible, input:focus-visible { outline: 2px solid rgba(90,140,255,.8); outline-offset: 2px; }
@media (max-width: 720px) { .ctl-btn { width: 38px; height: 38px; font-size: 16px; } }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
</style>
