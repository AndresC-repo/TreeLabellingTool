<template>
  <div ref="containerRef" class="canvas-container"
    @wheel.prevent="onWheel"
    @mousedown="onMouseDown"
    @mousemove="onMouseMove"
    @mouseup="onMouseUp"
    @mouseleave="onMouseLeave"
    @contextmenu.prevent
    :class="{ 'latlon-mode': latlonMode }"
  >
    <canvas ref="canvasRef" class="view-canvas"></canvas>
    <div v-if="loading && !loadError" class="overlay-msg">Loading…</div>
    <div v-if="loadError" class="load-error" @mousedown.stop @click.stop>
      <p class="load-error-title">Couldn't load the 2D view</p>
      <p class="load-error-detail">{{ loadError }}</p>
      <button @click="loadField(store.scalarField || 'elevation')">Retry</button>
    </div>
    <div class="info-badge" v-if="pointCount > 0 && !loadError">
      <template v-if="detail">
        {{ detail.pointCount.toLocaleString() }} pts in view
        <span class="dim">{{ detail.ratio < 0.995 ? `(${Math.round(detail.ratio * 100)}% of points here)` : '(full detail)' }}</span>
      </template>
      <template v-else>
        {{ pointCount.toLocaleString() }} pts
        <span v-if="decimationRatio < 0.995" class="dim">
          ({{ Math.round(decimationRatio * 100) }}% of file{{ decimationRatio < 0.995 ? ' — zoom in for full detail' : '' }})
        </span>
      </template>
      <span v-if="refining" class="dim"> · refining…</span>
    </div>
    <div v-if="zRange && (store.scalarField || 'elevation') === 'elevation' && !loadError" class="z-legend"
         title="Elevation colours run over this range. It ignores the lowest and highest 0.5% of heights and points classified as noise, so a few extreme points can't flatten the colours; points outside it get the end colour.">
      <span>{{ zRange[0].toFixed(1) }}</span>
      <span class="z-bar"></span>
      <span>{{ zRange[1].toFixed(1) }}</span>
    </div>
    <div v-if="extractError" class="extract-error" @click="extractError = null">{{ extractError }}</div>
    <!-- Lat/lon probe (🌐): hover shows WGS84, click or C copies -->
    <div v-if="latlonMode && latlonTip" class="latlon-tip" :style="{ left: latlonTip.x + 'px', top: latlonTip.y + 'px' }">
      <template v-if="latlonTip.text"><b>{{ latlonTip.text }}</b>
        <span class="sub">{{ latlonTip.copied ? 'copied ✓' : 'click or C = copy' }}</span></template>
      <template v-else>{{ latlonTip.msg }}</template>
    </div>
    <form class="goto-box" @submit.prevent="goTo" @mousedown.stop @click.stop @wheel.stop
          title="Paste a position, e.g. 40.72129, -73.99679 (also 40.72° N, 73.99° W). The map centres on it and marks it.">
      <input v-model="gotoText" placeholder="Go to lat, lon" spellcheck="false" @keydown.esc="clearMarker" />
      <button type="submit" :disabled="!gotoText.trim() || gotoBusy">{{ gotoBusy ? '…' : 'Go' }}</button>
      <button v-if="marker" type="button" class="clear" @click="clearMarker" title="Remove the marker">✕</button>
      <span v-if="gotoMsg" class="goto-msg" :class="{ err: gotoMsg.err }">{{ gotoMsg.text }}</span>
    </form>
    <button class="latlon-btn" :class="{ active: latlonMode }" @click.stop="latlonMode = !latlonMode" @mousedown.stop
            title="Lat/lon of the point under the mouse; click (or C) copies it. Selection tools pause while this is on.  [P]">
      🌐 Lat/lon <kbd>P</kbd>
    </button>
    <div class="point-size-ctrl">
      <button @click="changePointSize(-1)" :disabled="pointSize <= 1">−</button>
      <span>{{ pointSize }}px</span>
      <button @click="changePointSize(1)" :disabled="pointSize >= 8">+</button>
    </div>
    <!-- SVG overlay for selection drawing -->
    <svg class="svg-overlay"
      @mousedown="onSvgMouseDown"
      @mousemove="onSvgMouseMove"
      @mouseup="onSvgMouseUp"
      @click="onSvgClick"
      @contextmenu.prevent="onSvgContextMenu"
    >
      <rect
        v-if="store.activeTool === 'rectangle' && rectTool?.selecting?.value"
        :x="Math.min(rectTool.svgRect.x1, rectTool.svgRect.x2)"
        :y="Math.min(rectTool.svgRect.y1, rectTool.svgRect.y2)"
        :width="Math.abs(rectTool.svgRect.x2 - rectTool.svgRect.x1)"
        :height="Math.abs(rectTool.svgRect.y2 - rectTool.svgRect.y1)"
        fill="rgba(122,179,255,0.1)" stroke="#7ab3ff" stroke-width="1.5" stroke-dasharray="6,3"
      />
      <polyline
        v-if="store.activeTool === 'freehand' && freehandTool?.svgPoints?.value?.length > 0"
        :points="freehandTool.svgPoints.value.map(p => `${p.x},${p.y}`).join(' ')"
        fill="none" stroke="#ffd700" stroke-width="1.5"
      />
      <rect
        v-if="store.activeTool === 'fixed' && fixedTool?.hasRect?.value"
        :x="Math.min(fixedTool.svgRect.x1, fixedTool.svgRect.x2)"
        :y="Math.min(fixedTool.svgRect.y1, fixedTool.svgRect.y2)"
        :width="Math.abs(fixedTool.svgRect.x2 - fixedTool.svgRect.x1)"
        :height="Math.abs(fixedTool.svgRect.y2 - fixedTool.svgRect.y1)"
        fill="rgba(255,165,0,0.1)" stroke="#ffa500" stroke-width="1.5" stroke-dasharray="4,4"
      />
      <rect
        v-if="store.activeTool === 'fixed' && fixedTool?.isDrawing?.value"
        :x="Math.min(fixedTool?.svgRect?.x1 ?? 0, fixedTool?.svgRect?.x2 ?? 0)"
        :y="Math.min(fixedTool?.svgRect?.y1 ?? 0, fixedTool?.svgRect?.y2 ?? 0)"
        :width="Math.abs((fixedTool?.svgRect?.x2 ?? 0) - (fixedTool?.svgRect?.x1 ?? 0))"
        :height="Math.abs((fixedTool?.svgRect?.y2 ?? 0) - (fixedTool?.svgRect?.y1 ?? 0))"
        fill="rgba(255,165,0,0.05)" stroke="#ffa50080" stroke-width="1" stroke-dasharray="4,4"
      />
    </svg>
  </div>
</template>

<script setup>
import { useToastStore } from '../../stores/toast.js'
import { ref, shallowRef, reactive, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import { useView2DStore } from '../../stores/view2d.js'
import { useNaipStore } from '../../stores/naip.js'
import { useSelectionRect } from '../../composables/useSelectionRect.js'
import { useSelectionFreehand } from '../../composables/useSelectionFreehand.js'
import { useFixedRect } from '../../composables/useFixedRect.js'
import { get2DImage, extractPatch, getFileLonLatFit, locateLatLon } from '../../api/client.js'

const route = useRoute()
const sessionId = route.params.id
const store = useView2DStore()
const naip = useNaipStore()

const containerRef = ref(null)
const canvasRef = ref(null)
const loading = ref(false)
const pointCount = ref(0)
const decimationRatio = ref(1)
const toast = useToastStore()
const zRange = ref(null)   // [lo, hi] of the elevation colours (X-Z-Range)
const extractError = ref(null)

const loadError = ref(null)

// Image state — overview of the whole file (decimated sample)
let currentImage = null
let IMG_W = 2048, IMG_H = 2048
const pointSize = ref(4)

// Zoomed-in image of the visible area at full point density, drawn over the overview
// { img, bounds: {xmin,xmax,ymin,ymax}, pointCount, ratio }
const detail = shallowRef(null)
const refining = ref(false)
let detailAbort = null
let detailTimer = null
let overviewToken = 0
let pointSizeTimer = null
const bounds = reactive({ xmin: 0, xmax: 1, ymin: 0, ymax: 1 })
const pan = reactive({ offsetX: 0, offsetY: 0, scale: 1 })

// ── Coordinate mapping ───────────────────────────────────────────────────────

function toWorld(clientX, clientY) {
  const canvas = canvasRef.value
  if (!canvas) return { x: 0, y: 0 }
  const r = canvas.getBoundingClientRect()
  const imgX = (clientX - r.left - pan.offsetX) / pan.scale
  const imgY = (clientY - r.top  - pan.offsetY) / pan.scale
  return {
    x: bounds.xmin + (imgX / IMG_W) * (bounds.xmax - bounds.xmin),
    y: bounds.ymax - (imgY / IMG_H) * (bounds.ymax - bounds.ymin),
  }
}

function worldToCanvas(wx, wy) {
  const imgX = (wx - bounds.xmin) / (bounds.xmax - bounds.xmin) * IMG_W
  const imgY = (bounds.ymax - wy) / (bounds.ymax - bounds.ymin) * IMG_H
  return { x: pan.offsetX + imgX * pan.scale, y: pan.offsetY + imgY * pan.scale }
}

// ── Canvas drawing ───────────────────────────────────────────────────────────

function draw() {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  ctx.fillStyle = '#1a1a2e'
  ctx.fillRect(0, 0, canvas.width, canvas.height)
  if (currentImage) {
    ctx.imageSmoothingEnabled = false
    ctx.drawImage(currentImage, pan.offsetX, pan.offsetY, IMG_W * pan.scale, IMG_H * pan.scale)
  }
  const d = detail.value
  if (d) {
    const tl = worldToCanvas(d.bounds.xmin, d.bounds.ymax)
    const br = worldToCanvas(d.bounds.xmax, d.bounds.ymin)
    ctx.imageSmoothingEnabled = false
    ctx.drawImage(d.img, tl.x, tl.y, br.x - tl.x, br.y - tl.y)
  }
  drawHatches(ctx)
  drawNaip(ctx)
  drawMarker(ctx)
}

// ── Go to lat, lon: marker ──
function drawMarker(ctx) {
  const m = marker.value
  if (!m) return
  const p = worldToCanvas(m.x, m.y)
  ctx.save()
  ctx.lineWidth = 4; ctx.strokeStyle = 'rgba(0,0,0,0.75)'
  ctx.beginPath(); ctx.arc(p.x, p.y, 14, 0, Math.PI * 2); ctx.stroke()
  ctx.lineWidth = 2; ctx.strokeStyle = '#ffe14a'
  ctx.beginPath(); ctx.arc(p.x, p.y, 14, 0, Math.PI * 2); ctx.stroke()
  ctx.beginPath()
  for (const [a, b, c, d] of [[-24, 0, -8, 0], [8, 0, 24, 0], [0, -24, 0, -8], [0, 8, 0, 24]]) {
    ctx.moveTo(p.x + a, p.y + b); ctx.lineTo(p.x + c, p.y + d)
  }
  ctx.lineWidth = 4; ctx.strokeStyle = 'rgba(0,0,0,0.75)'; ctx.stroke()
  ctx.lineWidth = 2; ctx.strokeStyle = '#ffe14a'; ctx.stroke()
  ctx.font = '600 12px ui-monospace, monospace'
  const label = m.label
  const w = ctx.measureText(label).width
  ctx.fillStyle = 'rgba(10,14,30,0.9)'; ctx.fillRect(p.x + 18, p.y - 30, w + 10, 18)
  ctx.fillStyle = '#ffe14a'; ctx.fillText(label, p.x + 23, p.y - 17)
  ctx.restore()
}

// ── NAIP layers (optional, NaipHintsPanel scope="tile") ──────────────────────
// Image (RGB / NDVI) over the points, labelled area (cyan outline), Ventura trees (pink dots),
// true labels (cyan rings). All positions are in the file's coordinates, like the points.
const naipImgs = { rgb: null, ndvi: null }
function _naipImage(png) {
  const img = new Image()
  img.onload = () => draw()
  img.src = 'data:image/png;base64,' + png
  return img
}
watch(() => naip.tile, r => {
  naipImgs.rgb = r ? _naipImage(r.rgb_png) : null
  naipImgs.ndvi = r ? _naipImage(r.ndvi_png) : null
  draw()
})
watch(() => [naip.layers.area, naip.layers.rgb, naip.layers.ndvi, naip.layers.ventura, naip.layers.truth], () => draw())

function drawNaip(ctx) {
  const r = naip.tile
  if (!r) return
  const L = naip.layers
  const img = L.rgb ? naipImgs.rgb : (L.ndvi ? naipImgs.ndvi : null)
  if (img?.complete && img.naturalWidth) {
    const [x0, y0, x1, y1] = r.bounds
    const tl = worldToCanvas(x0, y1), br = worldToCanvas(x1, y0)
    ctx.save()
    ctx.globalAlpha = 0.92
    ctx.imageSmoothingEnabled = true
    ctx.drawImage(img, tl.x, tl.y, br.x - tl.x, br.y - tl.y)
    ctx.restore()
  }
  const year = naip.labelYear(r)
  if (L.area) {
    ctx.save()
    ctx.setLineDash([6, 4])
    ctx.strokeStyle = '#46e0ff'
    ctx.fillStyle = 'rgba(70,224,255,0.08)'
    ctx.lineWidth = 1.5
    for (const c of r.crops.filter(c => c.year === year)) {
      const pts = c.ring.map(([x, y]) => worldToCanvas(x, y))
      ctx.beginPath()
      ctx.moveTo(pts[0].x, pts[0].y)
      for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i].x, pts[i].y)
      ctx.closePath()
      ctx.fill()
      ctx.stroke()
    }
    ctx.restore()
  }
  // dot size grows when zooming in (about 1 m across), 2–6 px
  const ppu = Math.abs(worldToCanvas(1, 0).x - worldToCanvas(0, 0).x)
  const rad = Math.max(2, Math.min(6, ppu * 0.8))
  if (L.ventura && r.model) {
    ctx.fillStyle = '#ff46a2'
    ctx.beginPath()
    for (const t of r.ventura) {
      const p = worldToCanvas(t.x, t.y)
      ctx.moveTo(p.x + rad, p.y)
      ctx.arc(p.x, p.y, rad, 0, 2 * Math.PI)
    }
    ctx.fill()
  }
  if (L.truth) {
    ctx.strokeStyle = '#46e0ff'
    ctx.lineWidth = 2
    ctx.beginPath()
    for (const t of r.truth) {
      if (t.year !== year) continue
      const p = worldToCanvas(t.x, t.y)
      ctx.moveTo(p.x + rad + 1.5, p.y)
      ctx.arc(p.x, p.y, rad + 1.5, 0, 2 * Math.PI)
    }
    ctx.stroke()
  }
}

function drawHatches(ctx) {
  for (const region of store.labeledRegions) {
    if (region.selection_type === 'rectangle' && region.bounds_2d) {
      const b = region.bounds_2d
      const c = [
        worldToCanvas(b.x_min, b.y_min), worldToCanvas(b.x_max, b.y_min),
        worldToCanvas(b.x_max, b.y_max), worldToCanvas(b.x_min, b.y_max),
      ]
      ctx.beginPath()
      ctx.moveTo(c[0].x, c[0].y)
      for (let i = 1; i < c.length; i++) ctx.lineTo(c[i].x, c[i].y)
      ctx.closePath()
      ctx.fillStyle = 'rgba(100,180,255,0.18)'
      ctx.fill()
      ctx.strokeStyle = 'rgba(100,200,255,0.6)'
      ctx.lineWidth = 1.5
      ctx.stroke()
    } else if (region.selection_type === 'polygon' && region.polygon_2d?.length) {
      const c = region.polygon_2d.map(([wx, wy]) => worldToCanvas(wx, wy))
      ctx.beginPath()
      ctx.moveTo(c[0].x, c[0].y)
      for (let i = 1; i < c.length; i++) ctx.lineTo(c[i].x, c[i].y)
      ctx.closePath()
      ctx.fillStyle = 'rgba(255,215,0,0.15)'
      ctx.fill()
      ctx.strokeStyle = 'rgba(255,215,0,0.7)'
      ctx.lineWidth = 1.5
      ctx.stroke()
    }
  }
}

function fitImage() {
  const canvas = canvasRef.value
  if (!canvas) return
  const scale = Math.min(canvas.width / IMG_W, canvas.height / IMG_H) * 0.95
  pan.scale   = scale
  pan.offsetX = (canvas.width  - IMG_W * scale) / 2
  pan.offsetY = (canvas.height - IMG_H * scale) / 2
}

function syncCanvasSize() {
  const canvas     = canvasRef.value
  const container  = containerRef.value
  if (!canvas || !container) return
  canvas.width  = container.clientWidth
  canvas.height = container.clientHeight
  draw()
  scheduleDetail()
}

// ── Image loading ────────────────────────────────────────────────────────────

function changePointSize(delta) {
  const next = Math.max(1, Math.min(8, pointSize.value + delta))
  if (next === pointSize.value) return
  pointSize.value = next
  // Wait until the clicking stops, then re-render once
  clearTimeout(pointSizeTimer)
  pointSizeTimer = setTimeout(() => loadField(store.scalarField || 'elevation', { keepView: true }), 350)
}

function errorText(err) {
  if (err.response?.status === 404) return 'The file is no longer on the server.'
  if (!err.response) return 'The server could not be reached.'
  return `Server error ${err.response.status}.`
}

async function loadField(field, { keepView = false } = {}) {
  const token = ++overviewToken
  loading.value = true
  loadError.value = null
  clearDetail()
  try {
    const res = await get2DImage(sessionId, field, pointSize.value)
    if (token !== overviewToken) return   // a newer request superseded this one
    const h = res.headers
    bounds.xmin = parseFloat(h['x-bounds-xmin'])
    bounds.xmax = parseFloat(h['x-bounds-xmax'])
    bounds.ymin = parseFloat(h['x-bounds-ymin'])
    bounds.ymax = parseFloat(h['x-bounds-ymax'])
    const newW = parseInt(h['x-image-width']  ?? '2048')
    const newH = parseInt(h['x-image-height'] ?? '2048')
    pointCount.value      = parseInt(h['x-point-count']       ?? '0')
    decimationRatio.value = parseFloat(h['x-decimation-ratio'] ?? '1')
    const zr = (h['x-z-range'] || '').split(',').map(Number)
    zRange.value = zr.length === 2 && zr.every(Number.isFinite) ? zr : null
    const img = await blobToImage(res.data)
    if (token !== overviewToken) { URL.revokeObjectURL(img.src); return }
    if (currentImage) URL.revokeObjectURL(currentImage.src)
    currentImage = img
    const sizeChanged = newW !== IMG_W || newH !== IMG_H
    IMG_W = newW; IMG_H = newH
    if (!keepView || sizeChanged) fitImage()
    draw()
    scheduleDetail(0)
  } catch (err) {
    if (token !== overviewToken) return
    console.error('Failed to load 2D image:', err)
    loadError.value = errorText(err)
  } finally {
    if (token === overviewToken) loading.value = false
  }
}

function blobToImage(blob) {
  return new Promise((resolve, reject) => {
    const img = new window.Image()
    img.onload = () => resolve(img)
    img.onerror = () => { URL.revokeObjectURL(img.src); reject(new Error('Image could not be decoded')) }
    img.src = URL.createObjectURL(blob)
  })
}

// ── Full-detail image of the visible area ────────────────────────────────────
function clearDetail() {
  clearTimeout(detailTimer)
  detailAbort?.abort()
  detailAbort = null
  refining.value = false
  if (detail.value) URL.revokeObjectURL(detail.value.img.src)
  detail.value = null
}

function scheduleDetail(delay = 250) {
  clearTimeout(detailTimer)
  detailTimer = setTimeout(requestDetail, delay)
}

async function requestDetail() {
  const canvas = canvasRef.value
  if (!canvas || !currentImage || loadError.value) return

  // Visible world rectangle, clipped to the file's extent
  const r   = canvas.getBoundingClientRect()
  const tl  = toWorld(r.left, r.top)
  const brw = toWorld(r.right, r.bottom)
  const view = {
    xmin: Math.max(bounds.xmin, tl.x),  xmax: Math.min(bounds.xmax, brw.x),
    ymin: Math.max(bounds.ymin, brw.y), ymax: Math.min(bounds.ymax, tl.y),
  }
  if (view.xmax <= view.xmin || view.ymax <= view.ymin) return   // panned off the data

  // Only worth it when zoomed in: overview pixels are magnified, or only part of the file is visible
  const fracX = (view.xmax - view.xmin) / (bounds.xmax - bounds.xmin)
  const fracY = (view.ymax - view.ymin) / (bounds.ymax - bounds.ymin)
  const zoomedIn = pan.scale > 1.1 || (decimationRatio.value < 0.995 && Math.max(fracX, fracY) < 0.9)
  if (!zoomedIn) {
    if (detail.value) { clearDetail(); draw() }
    return
  }

  // Render at the on-screen size of that rectangle (server accepts 256–4096 px per side)
  let w = (view.xmax - view.xmin) / (bounds.xmax - bounds.xmin) * IMG_W * pan.scale
  let h = (view.ymax - view.ymin) / (bounds.ymax - bounds.ymin) * IMG_H * pan.scale
  const up = Math.max(1, 256 / Math.min(w, h))
  const down = Math.min(1, 4096 / Math.max(w * up, h * up))
  w = Math.round(Math.min(4096, Math.max(256, w * up * down)))
  h = Math.round(Math.min(4096, Math.max(256, h * up * down)))

  detailAbort?.abort()
  const ctrl = new AbortController()
  detailAbort = ctrl
  refining.value = true
  try {
    const res = await get2DImage(sessionId, store.scalarField || 'elevation', pointSize.value, w, h, { view, signal: ctrl.signal })
    const img = await blobToImage(res.data)
    if (ctrl.signal.aborted) { URL.revokeObjectURL(img.src); return }
    if (detail.value) URL.revokeObjectURL(detail.value.img.src)
    detail.value = {
      img,
      bounds: view,
      pointCount: parseInt(res.headers['x-point-count'] ?? '0'),
      ratio: parseFloat(res.headers['x-decimation-ratio'] ?? '1'),
    }
    draw()
  } catch (err) {
    // Not critical: the overview is still shown
    if (err.name !== 'CanceledError' && err.name !== 'AbortError') console.warn('Detail render failed:', err)
  } finally {
    if (detailAbort === ctrl) { detailAbort = null; refining.value = false }
  }
}

// ── Lifecycle ────────────────────────────────────────────────────────────────

let resizeObserver = null

onMounted(async () => {
  syncCanvasSize()
  resizeObserver = new ResizeObserver(syncCanvasSize)
  resizeObserver.observe(containerRef.value)
  await loadField(store.scalarField || 'elevation')
  await nextTick()
  const domRef = ref(canvasRef.value)
  rectTool.value     = useSelectionRect(toWorld, domRef)
  freehandTool.value = useSelectionFreehand(toWorld, domRef)
  fixedTool.value    = useFixedRect(toWorld, domRef)
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  clearTimeout(pointSizeTimer)
  overviewToken++
  clearDetail()
  if (currentImage) URL.revokeObjectURL(currentImage.src)
})

watch(() => store.scalarField, field => loadField(field, { keepView: true }))
watch(() => store.labeledRegions, () => draw(), { deep: true })

// ── Selection tools (assigned after mount) ───────────────────────────────────

const rectTool     = shallowRef(null)
const freehandTool = shallowRef(null)
const fixedTool    = shallowRef(null)

// ── Go to lat, lon ───────────────────────────────────────────────────────────
const gotoText = ref('')
const gotoBusy = ref(false)
const gotoMsg = ref(null)        // { text, err }
const marker = ref(null)         // { x, y, label } in file coordinates
function parseLatLon(text) {
  // "40.72129, -73.99679", "40.72129 -73.99679", "40.72° N, 73.99° W", "(40.7, -73.9)"
  const parts = [...text.matchAll(/(-?\d+(?:[.,]\d+)?)\s*°?\s*([NSEWnsew])?/g)]
    .map(m => ({ v: parseFloat(m[1].replace(',', '.')), h: (m[2] || '').toUpperCase() }))
    .filter(p => Number.isFinite(p.v))
  if (parts.length !== 2) return null
  let lat = null, lon = null
  for (const p of parts) {
    if (p.h === 'N' || p.h === 'S') lat = p.h === 'S' ? -Math.abs(p.v) : Math.abs(p.v)
    else if (p.h === 'E' || p.h === 'W') lon = p.h === 'W' ? -Math.abs(p.v) : Math.abs(p.v)
  }
  if (lat === null && lon === null) {
    ;[lat, lon] = [parts[0].v, parts[1].v]
    if (Math.abs(lat) > 90 && Math.abs(lon) <= 90) [lat, lon] = [lon, lat]   // pasted as lon, lat
  } else if (lat === null) lat = parts.find(p => !'EW'.includes(p.h) || !p.h).v
  else if (lon === null) lon = parts.find(p => !'NS'.includes(p.h) || !p.h).v
  if (!(Math.abs(lat) <= 90 && Math.abs(lon) <= 180)) return null
  return { lat, lon }
}
function centreOn(x, y) {
  const canvas = canvasRef.value
  if (!canvas) return
  const r = canvas.getBoundingClientRect()
  // zoom so about 80 m (in file units) fit across, unless already closer
  const pxPerUnit = IMG_W / Math.max(bounds.xmax - bounds.xmin, 1e-9)
  const want = r.width / (80 / (fileUnitScale || 1)) / pxPerUnit
  pan.scale = Math.max(pan.scale, want)
  const imgX = (x - bounds.xmin) / (bounds.xmax - bounds.xmin) * IMG_W
  const imgY = (bounds.ymax - y) / (bounds.ymax - bounds.ymin) * IMG_H
  pan.offsetX = r.width / 2 - imgX * pan.scale
  pan.offsetY = r.height / 2 - imgY * pan.scale
  draw()
  scheduleDetail()
}
let fileUnitScale = 1           // metres per file unit (from /locate)
async function goTo() {
  const ll = parseLatLon(gotoText.value)
  if (!ll) { gotoMsg.value = { text: 'Write it as lat, lon — e.g. 40.72129, -73.99679', err: true }; return }
  gotoBusy.value = true; gotoMsg.value = null
  try {
    let r = (await locateLatLon(sessionId, ll.lat, ll.lon)).data
    if (r.available && !r.inside && Math.abs(ll.lon) <= 90) {
      // maybe pasted as "lon, lat": use the swapped reading if that one is inside the file
      const r2 = (await locateLatLon(sessionId, ll.lon, ll.lat)).data
      if (r2.available && r2.inside) { r = r2; [ll.lat, ll.lon] = [ll.lon, ll.lat] }
    }
    if (!r.available) { gotoMsg.value = { text: r.reason || 'This file has no coordinate system.', err: true }; return }
    fileUnitScale = r.metres_per_unit || 1
    const label = `${ll.lat.toFixed(6)}, ${ll.lon.toFixed(6)}`
    if (!r.inside) {
      marker.value = null; draw()
      const d = r.distance_m >= 1000 ? (r.distance_m / 1000).toFixed(1) + ' km' : Math.round(r.distance_m) + ' m'
      gotoMsg.value = { text: `${label} is outside this file (${d} away)`, err: true }
      return
    }
    marker.value = { x: r.x, y: r.y, label }
    centreOn(r.x, r.y)
    gotoMsg.value = null
  } catch (err) {
    gotoMsg.value = { text: 'Could not locate: ' + (err.response?.data?.detail || err.message), err: true }
  } finally { gotoBusy.value = false }
}
function clearMarker() { marker.value = null; gotoMsg.value = null; draw() }

// ── Lat/lon probe (🌐) ───────────────────────────────────────────────────────
// The backend fits lon/lat = f(x, y) over the whole file once (routers/geo.py); evaluated per hover.
const latlonMode = ref(false)
const latlonTip = ref(null)
let lonlatFit = null
let lastLatLon = null
async function loadLonLatFit() {
  if (lonlatFit) return
  try { lonlatFit = (await getFileLonLatFit(sessionId)).data }
  catch { lonlatFit = { available: false, reason: 'Lat/lon not available (backend error).' } }
}
function probeLatLon(e) {
  const cRect = containerRef.value.getBoundingClientRect()
  const at = { x: e.clientX - cRect.left + 16, y: e.clientY - cRect.top + 16 }
  if (!lonlatFit) { latlonTip.value = { ...at, msg: 'Loading…' }; loadLonLatFit(); return }
  if (!lonlatFit.available) { latlonTip.value = { ...at, msg: lonlatFit.reason || 'No coordinate system in the file.' }; return }
  const w = toWorld(e.clientX, e.clientY)
  if (w.x < bounds.xmin || w.x > bounds.xmax || w.y < bounds.ymin || w.y > bounds.ymax) {
    latlonTip.value = null; lastLatLon = null; return
  }
  const f = lonlatFit
  const u = (w.x - f.cx) / f.scale, v = (w.y - f.cy) / f.scale
  const t = [1, u, v, u * u, u * v, v * v]
  const dot = c => c.reduce((s, ci, k) => s + ci * t[k], 0)
  lastLatLon = [dot(f.lat), dot(f.lon)]
  latlonTip.value = { ...at, text: `${lastLatLon[0].toFixed(6)}, ${lastLatLon[1].toFixed(6)}`, copied: false }
}
async function copyLatLon() {
  if (!latlonMode.value || !lastLatLon) return
  const txt = `${lastLatLon[0].toFixed(6)}, ${lastLatLon[1].toFixed(6)}`
  try { await navigator.clipboard.writeText(txt) } catch { /* not allowed (http) */ }
  if (latlonTip.value) latlonTip.value = { ...latlonTip.value, copied: true }
}
watch(latlonMode, on => { if (on) loadLonLatFit(); else latlonTip.value = null })
function onLatLonKey(e) {
  if (e.ctrlKey || e.metaKey || e.altKey || e.target.closest?.('input, textarea, select, [contenteditable]')) return
  const k = e.key.toLowerCase()
  if (k === 'p') { latlonMode.value = !latlonMode.value; e.preventDefault() }
  else if (k === 'c' && latlonMode.value) { copyLatLon(); e.preventDefault() }
}
onMounted(() => window.addEventListener('keydown', onLatLonKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onLatLonKey))

// ── Pan (middle mouse / Alt+left) ───────────────────────────────────────────

let isPanning = false, lastX = 0, lastY = 0

let didPan = false
function onMouseDown(e) {
  if (e.button === 1 || e.button === 2 || (e.button === 0 && (e.altKey || e.ctrlKey))) {
    isPanning = true; didPan = false; lastX = e.clientX; lastY = e.clientY; e.preventDefault()
  }
}
function onMouseMove(e) {
  if (!isPanning) return
  pan.offsetX += e.clientX - lastX
  pan.offsetY += e.clientY - lastY
  lastX = e.clientX; lastY = e.clientY
  didPan = true
  draw()
}
function endPan() {
  if (isPanning && didPan) scheduleDetail()
  isPanning = false
}
function onMouseUp()    { endPan() }
function onMouseLeave() { endPan() }

function onWheel(e) {
  const factor   = e.deltaY > 0 ? 1 / 1.15 : 1.15
  const newScale = Math.max(0.01, pan.scale * factor)
  const canvas   = canvasRef.value
  const r        = canvas.getBoundingClientRect()
  const cx = e.clientX - r.left
  const cy = e.clientY - r.top
  pan.offsetX = cx - (cx - pan.offsetX) * (newScale / pan.scale)
  pan.offsetY = cy - (cy - pan.offsetY) * (newScale / pan.scale)
  pan.scale   = newScale
  draw()
  scheduleDetail()
}

// ── SVG event routing ────────────────────────────────────────────────────────

function onSvgMouseDown(e) {
  if (latlonMode.value) return
  if (e.button === 1 || (e.button === 0 && (e.altKey || e.ctrlKey))) return
  if (store.activeTool === 'rectangle') rectTool.value?.onMouseDown(e)
  else if (store.activeTool === 'fixed') fixedTool.value?.onMouseDown(e)
}
function onSvgMouseMove(e) {
  if (latlonMode.value) { probeLatLon(e); return }
  if (store.activeTool === 'rectangle') rectTool.value?.onMouseMove(e)
  else if (store.activeTool === 'fixed') fixedTool.value?.onMouseMove(e)
}
async function onSvgMouseUp(e) {
  if (latlonMode.value) return
  if (e.button === 1 || e.button === 2 || (e.button === 0 && (e.altKey || e.ctrlKey))) return
  if (store.activeTool === 'rectangle') {
    const b = rectTool.value?.onMouseUp(e)
    if (b) await doExtract('rectangle', b, null)
  } else if (store.activeTool === 'fixed') {
    const b = fixedTool.value?.onMouseUp(e)
    if (b) await doExtract('rectangle', b, null)
  }
}
function onSvgClick(e) {
  if (latlonMode.value) { copyLatLon(); return }
  if (store.activeTool === 'freehand') freehandTool.value?.onClick(e)
}
async function onSvgContextMenu(e) {
  if (store.activeTool !== 'freehand') return
  const polygon = freehandTool.value?.onContextMenu(e)
  if (polygon) await doExtract('polygon', null, polygon)
}

async function doExtract(selectionType, bounds2d, polygon2d) {
  try {
    const payload = { selection_type: selectionType, remove_noise: store.removeNoise }
    if (bounds2d)  payload.bounds_2d  = bounds2d
    if (polygon2d) payload.polygon_2d = polygon2d
    const res = await extractPatch(sessionId, payload)
    if (res.data.noise_removed) {
      toast.info(`patch_${res.data.patch_number}: removed ${res.data.noise_removed.toLocaleString()} noise point${res.data.noise_removed === 1 ? '' : 's'}.`)
    }
    store.addRegion({
      patch_id:       res.data.patch_id,
      patch_number:   res.data.patch_number,
      point_count:    res.data.point_count,
      selection_type: selectionType,
      bounds_2d:      bounds2d,
      polygon_2d:     polygon2d,
    })
    draw()
  } catch (err) {
    console.error('Patch extraction failed:', err)
    extractError.value = err.response?.data?.detail || 'No points found in selection — try a larger area'
  }
}
</script>

<style scoped>
.canvas-container {
  position: relative; width: 100%; height: 100%; overflow: hidden;
  cursor: grab;
}
.canvas-container:active { cursor: grabbing; }
.view-canvas { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
.overlay-msg {
  position: absolute; top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  color: #adf; font-size: 1.1rem; pointer-events: none;
}
.z-legend {
  position: absolute; top: 38px; right: 12px; display: flex; align-items: center; gap: 6px;
  background: rgba(0,0,0,0.6); color: #aab; padding: 3px 10px; border-radius: 8px;
  font: 11px ui-monospace, monospace; cursor: help;
}
.z-bar { width: 90px; height: 7px; border-radius: 3px; background: linear-gradient(90deg, #0000ff, #00ff00 33%, #ffff00 67%, #ff0000 100%); }
.info-badge {
  position: absolute; top: 10px; right: 12px;
  background: rgba(0,0,0,0.6); color: #cce;
  padding: 3px 10px; border-radius: 8px; font-size: 12px; pointer-events: none;
}
.dim { opacity: 0.7; margin-left: 4px; }
.goto-box {
  position: absolute; bottom: 12px; right: 232px; z-index: 10; pointer-events: all;
  display: flex; align-items: center; gap: 4px;
  background: rgba(0,0,0,0.6); padding: 3px 5px; border-radius: 8px;
}
.goto-box input {
  width: 190px; background: #0e1226; color: #eef; border: 1px solid #2a3456; border-radius: 5px;
  padding: 3px 7px; font: 12px ui-monospace, monospace;
}
.goto-box input:focus { outline: none; border-color: #5a8adf; }
.goto-box button { background: #2d4580; color: #fff; border: none; border-radius: 5px; padding: 3px 9px; font-size: 12px; cursor: pointer; }
.goto-box button:disabled { opacity: 0.45; cursor: default; }
.goto-box button.clear { background: none; color: #9ab; padding: 3px 5px; }
.goto-msg {
  position: absolute; bottom: calc(100% + 6px); right: 0; white-space: nowrap;
  background: rgba(10,14,30,0.92); color: #cde; border: 1px solid #4a64a0; border-radius: 6px; padding: 3px 8px; font-size: 11.5px;
}
.goto-msg.err { color: #fbb; border-color: #8a4a4a; }
.latlon-btn {
  position: absolute; bottom: 12px; right: 118px; z-index: 10; pointer-events: all;
  background: rgba(0,0,0,0.6); color: #cde; border: 1px solid transparent; border-radius: 8px;
  padding: 4px 9px; font-size: 12px; cursor: pointer;
}
.latlon-btn:hover { color: #fff; }
.latlon-btn.active { background: #2d4580; border-color: #5a8adf; color: #fff; }
.latlon-btn kbd { font-size: 10px; padding: 0 4px; border: 1px solid #556; border-radius: 3px; margin-left: 3px; color: #9ab; }
.latlon-mode .svg-overlay { cursor: crosshair; }
.latlon-tip {
  position: absolute; z-index: 20; pointer-events: none; white-space: nowrap;
  background: rgba(10, 14, 30, 0.92); color: #eef; border: 1px solid #4a64a0; border-radius: 6px;
  padding: 4px 8px; font: 12px ui-monospace, monospace;
}
.latlon-tip .sub { display: block; font: 10.5px system-ui, sans-serif; color: #8fa3c8; }
.point-size-ctrl {
  position: absolute; bottom: 12px; right: 12px; z-index: 10;
  display: flex; align-items: center; gap: 6px;
  background: rgba(0,0,0,0.6); padding: 4px 8px;
  border-radius: 8px; pointer-events: all;
}
.point-size-ctrl button {
  background: #2a3a5a; border: 1px solid #445; color: #eee;
  width: 24px; height: 24px; border-radius: 4px;
  cursor: pointer; font-size: 16px; line-height: 1;
  display: flex; align-items: center; justify-content: center;
}
.point-size-ctrl button:hover:not(:disabled) { background: #3a4a7a; }
.point-size-ctrl button:disabled { opacity: 0.35; cursor: default; }
.point-size-ctrl span { color: #cce; font-size: 12px; min-width: 28px; text-align: center; }
.svg-overlay {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  pointer-events: all; z-index: 5;
}
.load-error {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  z-index: 30; text-align: center;
  background: #1a1a30; border: 1px solid #a44; border-radius: 10px;
  padding: 20px 28px; display: flex; flex-direction: column; align-items: center; gap: 8px;
}
.load-error-title { color: #fcc; font-size: 15px; font-weight: 600; }
.load-error-detail { color: #aab; font-size: 13px; }
.load-error button {
  margin-top: 6px; background: #2a3a5a; border: 1px solid #445; color: #eee;
  padding: 5px 16px; border-radius: 6px; cursor: pointer; font-size: 13px;
}
.load-error button:hover { background: #3a4a7a; }
.extract-error {
  position: absolute; bottom: 50px; left: 50%; transform: translateX(-50%);
  background: rgba(180,40,40,0.9); color: #fff; padding: 8px 18px;
  border-radius: 8px; font-size: 13px; cursor: pointer; z-index: 20;
  max-width: 80%; text-align: center;
}
</style>
