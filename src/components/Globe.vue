<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, shallowRef, watch } from 'vue'
import { geoDistance, geoGraticule10, geoInterpolate, geoOrthographic, geoPath, type GeoPermissibleObjects } from 'd3-geo'
import { feature, mesh } from 'topojson-client'
import worldUrl from 'world-atlas/countries-110m.json?url'
import crabUrl from '../assets/atri/crab.webp'
import type { GlobePoint } from '../types'
import Icon from './Icon.vue'

const props = defineProps<{
  points: GlobePoint[]
  paused: boolean
  dark: boolean
  speed: number
  routes: boolean
  focus: { lat: number; lon: number; seq: number } | null
}>()
const emit = defineEmits<{ select: [point: GlobePoint]; crab: [] }>()

const TAU = Math.PI * 2
const HALF = Math.PI / 2
const wrap = ref<HTMLDivElement>()
const canvas = ref<HTMLCanvasElement>()
const hover = shallowRef<{ p: GlobePoint; x: number; y: number } | null>(null)
const loaded = ref(false)

let land: any = null
let borders: any = null
const graticule = geoGraticule10()
const proj = geoOrthographic().clipAngle(90).precision(0.5)
let size = 420
let dpr = 1
const rot: [number, number, number] = [-128, -24, 0]
let tweenFrom: [number, number] | null = null
let tweenTo: [number, number] | null = null
let tweenT = 0
let pointerId: number | null = null
let moved = false
let lastX = 0
let lastY = 0
let downX = 0
let downY = 0
let idleUntil = 0
let raf = 0
let lastT = 0
let crabAngle = 0.8
let crabPos: { x: number; y: number; front: boolean } = { x: -99, y: -99, front: false }
let screenPins: { p: GlobePoint; x: number; y: number }[] = []
let ro: ResizeObserver | null = null
let observer: IntersectionObserver | null = null
let visible = false
const motion = matchMedia('(prefers-reduced-motion: reduce)')
let mapKey = ''
let gridPath: Path2D
let landPath: Path2D | null
let borderPath: Path2D | null
const crabImg = new Image()
crabImg.onload = requestDraw
crabImg.src = crabUrl

function palette() {
  return props.dark
    ? {
        ring: '#d7e4ff',
        ink: '#0a1630',
        ocean: ['#5c9be0', '#1f5299', '#0c2955'],
        land: '#62b27a',
        coast: '#e3d496',
        border: 'rgba(8,40,26,.35)',
        grat: 'rgba(255,255,255,.10)',
        route: '#ffd36b',
        shade: 'rgba(2,8,30,.5)',
        shine: 'rgba(255,255,255,.35)',
        label: '#1e2f52',
        labelText: '#f4ead6',
      }
    : {
        ring: '#ffffff',
        ink: '#4a2c1a',
        ocean: ['#b3f0ff', '#48bbef', '#1d7cc8'],
        land: '#a3df72',
        coast: '#ffe49c',
        border: 'rgba(58,96,36,.38)',
        grat: 'rgba(255,255,255,.3)',
        route: '#ff5d73',
        shade: 'rgba(8,36,92,.3)',
        shine: 'rgba(255,255,255,.6)',
        label: '#fffaf0',
        labelText: '#4a2c1a',
      }
}

function hash(s: string) {
  let h = 0
  for (let i = 0; i < s.length; i++) h = (h * 31 + s.charCodeAt(i)) | 0
  return (h % 1000) / 159
}

function resize() {
  const el = wrap.value
  const cv = canvas.value
  if (!el || !cv) return
  const width = el.clientWidth
  const ratio = Math.min(2, window.devicePixelRatio || 1)
  if (!width || (size === width && ratio === dpr && cv.width === Math.round(width * ratio) && cv.height === cv.width)) return
  size = width
  dpr = ratio
  cv.width = Math.round(size * dpr)
  cv.height = Math.round(size * dpr)
  hover.value = null
  mapKey = ''
  // Resizing clears the canvas, and the animation may be paused under the detail panel.
  draw(motion.matches ? 0 : performance.now())
}

function geom() {
  const cx = size / 2
  const cy = size / 2
  const r = Math.max(1, size / 2 - Math.max(30, size * 0.1))
  return { cx, cy, r }
}

function drawPin(ctx: CanvasRenderingContext2D, x: number, y: number, fill: string, dot: string, ink: string, s: number) {
  const R = 8.5 * s
  const hy = y - 19 * s
  ctx.beginPath()
  ctx.moveTo(x, y)
  ctx.bezierCurveTo(x - 2 * s, y - 6 * s, x - R, hy + 7 * s, x - R, hy)
  ctx.arc(x, hy, R, Math.PI, 0)
  ctx.bezierCurveTo(x + R, hy + 7 * s, x + 2 * s, y - 6 * s, x, y)
  ctx.closePath()
  ctx.fillStyle = fill
  ctx.fill()
  ctx.lineWidth = 2.2
  ctx.strokeStyle = ink
  ctx.stroke()
  ctx.beginPath()
  ctx.arc(x, hy, 3.8 * s, 0, TAU)
  ctx.fillStyle = dot
  ctx.fill()
  ctx.lineWidth = 1.6
  ctx.strokeStyle = '#ffffff'
  ctx.stroke()
  ctx.beginPath()
  ctx.ellipse(x - R * 0.45, hy - R * 0.45, R * 0.28, R * 0.16, -0.7, 0, TAU)
  ctx.fillStyle = 'rgba(255,255,255,.7)'
  ctx.fill()
}

function roundRect(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number) {
  ctx.beginPath()
  ctx.moveTo(x + r, y)
  ctx.arcTo(x + w, y, x + w, y + h, r)
  ctx.arcTo(x + w, y + h, x, y + h, r)
  ctx.arcTo(x, y + h, x, y, r)
  ctx.arcTo(x, y, x + w, y, r)
  ctx.closePath()
}

function orbit(cx: number, cy: number, r: number) {
  const rx = r + size * 0.065
  const ry = rx * 0.3
  const tilt = -0.3
  return { rx, ry, tilt }
}

function drawCrab(ctx: CanvasRenderingContext2D, cx: number, cy: number, r: number, front: boolean, now: number, ink: string) {
  const { rx, ry, tilt } = orbit(cx, cy, r)
  // half of the orbit ring
  ctx.save()
  ctx.setLineDash([4, 6])
  ctx.lineWidth = 1.5
  ctx.strokeStyle = props.dark ? 'rgba(215,228,255,.35)' : 'rgba(74,44,26,.25)'
  ctx.beginPath()
  ctx.ellipse(cx, cy, rx, ry, tilt, front ? 0 : Math.PI, front ? Math.PI : TAU)
  ctx.stroke()
  ctx.restore()
  const ex = Math.cos(crabAngle) * rx
  const ey = Math.sin(crabAngle) * ry
  const x = cx + ex * Math.cos(tilt) - ey * Math.sin(tilt)
  const y = cy + ex * Math.sin(tilt) + ey * Math.cos(tilt)
  const isFront = Math.sin(crabAngle) > 0
  if (isFront !== front) return
  crabPos = { x, y, front: isFront }
  if (!crabImg.complete || !crabImg.naturalWidth) return
  const depth = 0.72 + 0.28 * Math.sin(crabAngle)
  const w = size * 0.1 * depth
  const h = (w * crabImg.naturalHeight) / crabImg.naturalWidth
  ctx.save()
  ctx.globalAlpha = front ? 1 : 0.55
  ctx.translate(x, y)
  ctx.rotate(Math.sin(now / 180) * 0.12)
  ctx.drawImage(crabImg, -w / 2, -h / 2, w, h)
  ctx.restore()
  void ink
}

// Reuse the projected paths for a stationary globe and for both coastline strokes.
function projectMap() {
  const { cx, cy, r } = geom()
  proj.scale(r).translate([cx, cy]).rotate(rot)
  function project(shape: GeoPermissibleObjects) {
    // d3 streams into the current path. Each Path2D already starts empty.
    const path = Object.assign(new Path2D(), { beginPath() {} })
    geoPath(proj, path)(shape)
    return path
  }
  gridPath = project(graticule)
  landPath = land ? project(land) : null
  borderPath = borders ? project(borders) : null
}

function drawSurface(ctx: CanvasRenderingContext2D, c: ReturnType<typeof palette>) {
  const { cx, cy, r } = geom()
  const key = [rot[0], rot[1], loaded.value].join()
  if (mapKey !== key) {
    projectMap()
    mapKey = key
  }

  // sticker rim
  ctx.beginPath()
  ctx.arc(cx, cy, r + 7, 0, TAU)
  ctx.fillStyle = c.ring
  ctx.fill()
  ctx.lineWidth = 3
  ctx.strokeStyle = c.ink
  ctx.stroke()

  // ocean
  const g = ctx.createRadialGradient(cx - r * 0.35, cy - r * 0.4, r * 0.05, cx, cy, r)
  g.addColorStop(0, c.ocean[0])
  g.addColorStop(0.55, c.ocean[1])
  g.addColorStop(1, c.ocean[2])
  ctx.beginPath()
  ctx.arc(cx, cy, r, 0, TAU)
  ctx.fillStyle = g
  ctx.fill()

  ctx.lineWidth = 1
  ctx.strokeStyle = c.grat
  ctx.stroke(gridPath)

  if (landPath && borderPath) {
    ctx.lineJoin = 'round'
    ctx.lineCap = 'round'
    ctx.lineWidth = Math.max(4, r * 0.03)
    ctx.strokeStyle = c.coast
    ctx.stroke(landPath)
    ctx.fillStyle = c.land
    ctx.fill(landPath)
    ctx.lineWidth = 0.8
    ctx.strokeStyle = c.border
    ctx.stroke(borderPath)
    ctx.lineWidth = 1.6
    ctx.strokeStyle = c.ink
    ctx.stroke(landPath)
  }

  // cartoon shading + shine
  ctx.save()
  ctx.beginPath()
  ctx.arc(cx, cy, r, 0, TAU)
  ctx.clip()
  const sh = ctx.createRadialGradient(cx - r * 0.3, cy - r * 0.35, r * 0.55, cx, cy, r * 1.05)
  sh.addColorStop(0, 'rgba(0,0,0,0)')
  sh.addColorStop(1, c.shade)
  ctx.fillStyle = sh
  ctx.fillRect(cx - r, cy - r, r * 2, r * 2)
  ctx.beginPath()
  ctx.ellipse(cx - r * 0.45, cy - r * 0.5, r * 0.24, r * 0.1, -0.75, 0, TAU)
  ctx.fillStyle = c.shine
  ctx.fill()
  ctx.beginPath()
  ctx.arc(cx - r * 0.16, cy - r * 0.7, r * 0.035, 0, TAU)
  ctx.fill()
  ctx.restore()

  ctx.beginPath()
  ctx.arc(cx, cy, r, 0, TAU)
  ctx.lineWidth = 3
  ctx.strokeStyle = c.ink
  ctx.stroke()
}

type VisiblePin = { p: GlobePoint; x: number; y: number; a: number }
const MAX_ROUTES = 15

function makeRoute(from: GlobePoint, to: GlobePoint) {
  const a: [number, number] = [from.lon, from.lat]
  const b: [number, number] = [to.lon, to.lat]
  return {
    from: from.key,
    to: to.key,
    line: { type: 'LineString' as const, coordinates: [a, b] },
    interpolate: geoInterpolate(a, b),
    phase: Math.abs(hash(from.key + '/' + to.key)) % 1,
  }
}

let routes: ReturnType<typeof makeRoute>[] = []
let routePins: GlobePoint[] = []

function updateRoutes(pins: VisiblePin[], opacity: Map<string, number>) {
  if (pins.length === routePins.length && pins.every(({ p }, i) => p === routePins[i])) return
  routePins = pins.map(({ p }) => p)
  // Keep existing connections when a new city appears at the horizon.
  routes = routes.filter(({ from, to }) => opacity.has(from) && opacity.has(to))
  for (let i = 0; i < pins.length && routes.length < MAX_ROUTES; i++) {
    const from = pins[i].p
    for (let j = i + 1; j < pins.length && routes.length < MAX_ROUTES; j++) {
      const to = pins[j].p
      if (routes.some((route) =>
        (route.from === from.key && route.to === to.key) || (route.from === to.key && route.to === from.key)
      )) continue
      if (geoDistance([from.lon, from.lat], [to.lon, to.lat]) < 0.01) continue
      routes.push(makeRoute(from, to))
    }
  }
}

function drawRoutes(ctx: CanvasRenderingContext2D, now: number, c: ReturnType<typeof palette>, pins: VisiblePin[]) {
  const opacity = new Map(pins.map(({ p, a }) => [p.key, a]))
  updateRoutes(pins, opacity)
  const { cx, cy, r } = geom()
  const path = geoPath(proj, ctx)
  ctx.save()
  // Keep the stroke and moving dots inside the globe's outline.
  ctx.beginPath()
  ctx.arc(cx, cy, Math.max(0, r - 1.5), 0, TAU)
  ctx.clip()
  ctx.lineDashOffset = -now * 0.03
  for (const { from, to, line, interpolate, phase } of routes) {
    const alpha = Math.min(opacity.get(from) ?? 0, opacity.get(to) ?? 0)
    if (!alpha) continue
    ctx.globalAlpha = alpha
    ctx.setLineDash([7, 7])
    ctx.beginPath()
    path(line)
    ctx.lineWidth = 5
    ctx.strokeStyle = c.ink
    ctx.stroke()
    ctx.lineWidth = 2.6
    ctx.strokeStyle = c.route
    ctx.stroke()

    const [x, y] = proj(interpolate((now / 2600 + phase) % 1))!
    ctx.setLineDash([])
    ctx.beginPath()
    ctx.arc(x, y, 4, 0, TAU)
    ctx.fillStyle = '#fff'
    ctx.fill()
    ctx.lineWidth = 2
    ctx.strokeStyle = c.ink
    ctx.stroke()
  }
  ctx.restore()
}

type Label = { side: number; since: number; left: number; right: number; y: number }
const LABEL_GAP = 6
const LABEL_HOLD = 1200 // ms
let labels = new Map<string, Label>()

// A label stays put while its place is free. Moving or returning needs some spare room, so it doesn't flicker.
function placeLabels(ctx: CanvasRenderingContext2D, pins: VisiblePin[], now: number) {
  const previous = labels
  labels = new Map()
  const hovered = hover.value?.p.key
  const candidates = pins
    .filter(({ p }) => pins.length <= 8 || p.key === hovered)
    .sort((a, b) => Number(!previous.get(a.p.key)?.side) - Number(!previous.get(b.p.key)?.side))
  for (const { p, x, y } of candidates) {
    const s = p.key === hovered ? 1.25 : 1
    const w = Math.min(ctx.measureText(p.label).width, size * 0.38) + 14
    // Leave out the pin's bobbing, which would move the label in and out of collisions.
    const ly = Math.max(12, y - 19 * s)
    const leftOf = (side: number) => (side > 0 ? x + 14 * s : x - 14 * s - w)
    const fits = (side: number, gap: number) => {
      const left = leftOf(side)
      const right = left + w
      if (left < 2 || right > size - 2) return false
      for (const l of labels.values()) {
        if (l.side && Math.abs(l.y - ly) < 23 + gap && left < l.right + 3 + gap && right > l.left - 3 - gap) return false
      }
      return !pins.some((pin) =>
        pin.p !== p && pin.x > left - 12 - gap && pin.x < right + 18 + gap && pin.y > ly - 12 - gap && pin.y < ly + 48 + gap
      )
    }

    const old = previous.get(p.key)
    let side = 0
    if (old?.side && fits(old.side, 0)) side = old.side
    else if (!old || motion.matches || now - old.since > LABEL_HOLD) side = [1, -1].find((v) => fits(v, LABEL_GAP)) ?? 0
    const left = leftOf(side)
    labels.set(p.key, { side, since: old?.side === side ? old.since : now, left, right: left + w, y: ly })
  }
}

function draw(now: number) {
  const ctx = canvas.value?.getContext('2d')
  if (!ctx) return
  const c = palette()
  const { cx, cy, r } = geom()
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  ctx.clearRect(0, 0, size, size)
  const center: [number, number] = [-rot[0], -rot[1]]
  drawCrab(ctx, cx, cy, r, false, now, c.ink)
  drawSurface(ctx, c)

  // Both endpoints must be visible. Fade each route with its dimmer pin.
  const vis: VisiblePin[] = []
  for (const p of props.points) {
    const ll: [number, number] = [p.lon, p.lat]
    const d = geoDistance(ll, center)
    if (d > HALF - 0.05) continue
    const a = Math.min(1, (HALF - 0.05 - d) / 0.25)
    const [x, y] = proj(ll)!
    vis.push({ p, x, y, a })
  }
  if (props.routes && vis.length > 1) {
    drawRoutes(ctx, now, c, vis)
  }

  screenPins = []
  ctx.font = '600 12px Fredoka, "Microsoft YaHei UI", "PingFang SC", sans-serif'
  placeLabels(ctx, vis, now)
  for (const { p, x, y, a } of vis) {
    const anyOn = p.nodes.some((n) => n.online)
    const allOn = p.nodes.every((n) => n.online)
    const st = allOn ? '#35dc95' : anyOn ? '#ffbe3a' : '#9aa3b5'
    const isHover = hover.value?.p.key === p.key
    const s = isHover ? 1.25 : 1
    const bob = motion.matches ? 0 : Math.sin(now / 420 + hash(p.key)) * 2
    ctx.globalAlpha = a
    if (anyOn && !motion.matches) {
      for (let k = 0; k < 2; k++) {
        const ph = (now / 1700 + k * 0.5) % 1
        const rr = 6 + ph * 24
        ctx.beginPath()
        ctx.ellipse(x, y, rr, rr * 0.55, 0, 0, TAU)
        ctx.lineWidth = 2.2
        ctx.strokeStyle = st
        ctx.globalAlpha = a * (1 - ph)
        ctx.stroke()
      }
      ctx.globalAlpha = a
    }
    ctx.beginPath()
    ctx.ellipse(x, y, 6, 2.6, 0, 0, TAU)
    ctx.fillStyle = 'rgba(0,0,0,.28)'
    ctx.fill()
    drawPin(ctx, x, y - bob, anyOn ? '#ff4d5e' : '#a7adbb', st, c.ink, s)
    if (p.nodes.length > 1) {
      const bx = x + 9 * s
      const by = y - bob - 28 * s
      ctx.beginPath()
      ctx.arc(bx, by, 7.5, 0, TAU)
      ctx.fillStyle = '#ffd84a'
      ctx.fill()
      ctx.lineWidth = 2
      ctx.strokeStyle = c.ink
      ctx.stroke()
      ctx.fillStyle = '#4a2c1a'
      ctx.textAlign = 'center'
      ctx.textBaseline = 'middle'
      ctx.font = '700 10px Fredoka, sans-serif'
      ctx.fillText(String(p.nodes.length), bx, by + 0.5)
      ctx.font = '600 12px Fredoka, "Microsoft YaHei UI", "PingFang SC", sans-serif'
    }
    screenPins.push({ p, x, y: y - bob - 18 * s })
    const label = labels.get(p.key)
    if (label?.side) {
      const { left, right } = label
      const ly = Math.max(12, y - bob - 19 * s)
      roundRect(ctx, left, ly - 10, right - left, 20, 10)
      ctx.fillStyle = c.label
      ctx.fill()
      ctx.lineWidth = 2
      ctx.strokeStyle = c.ink
      ctx.stroke()
      ctx.fillStyle = c.labelText
      ctx.textAlign = 'left'
      ctx.textBaseline = 'middle'
      ctx.fillText(p.label, left + 7, ly + 0.5, right - left - 14)
    }
  }
  ctx.globalAlpha = 1
  if (hover.value) {
    const current = screenPins.find(({ p }) => p.key === hover.value?.p.key)
    if (current?.p !== hover.value.p) hover.value = current ?? null
  }

  drawCrab(ctx, cx, cy, r, true, now, c.ink)
}

function ease(t: number) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2
}

function requestDraw() {
  if (!raf && visible && !document.hidden && !props.paused) raf = requestAnimationFrame(frame)
}

function syncAnimation() {
  cancelAnimationFrame(raf)
  raf = 0
  lastT = 0
  hover.value = null
  requestDraw()
}

function frame(now: number) {
  raf = 0
  // Limit idle animation to about 30 fps, keeping direct manipulation responsive.
  if (!motion.matches && pointerId === null && !tweenTo && lastT && now - lastT < 1000 / 30 - 1) {
    requestDraw()
    return
  }
  const dt = lastT ? Math.min(0.1, (now - lastT) / 1000) : 0
  lastT = now
  if (tweenTo && tweenFrom) {
    tweenT = motion.matches ? 1 : Math.min(1, tweenT + dt / 1.2)
    const e = ease(tweenT)
    rot[0] = tweenFrom[0] + (tweenTo[0] - tweenFrom[0]) * e
    rot[1] = tweenFrom[1] + (tweenTo[1] - tweenFrom[1]) * e
    if (tweenT >= 1) {
      tweenTo = null
      idleUntil = now + 5000
    }
  } else if (!motion.matches && pointerId === null && !hover.value && now > idleUntil) {
    rot[0] += props.speed * dt
  }
  if (!motion.matches) crabAngle += dt * 0.55
  draw(motion.matches ? 0 : now)
  if (!motion.matches) requestDraw()
}

function local(e: PointerEvent) {
  const rect = canvas.value!.getBoundingClientRect()
  return { x: (e.clientX - rect.left) * size / rect.width, y: (e.clientY - rect.top) * size / rect.height }
}

function hitPin(x: number, y: number) {
  let best: { p: GlobePoint; x: number; y: number } | null = null
  let bd = 20
  for (const sp of screenPins) {
    const d = Math.hypot(sp.x - x, sp.y - y)
    if (d < bd) {
      bd = d
      best = sp
    }
  }
  return best
}

function onDown(e: PointerEvent) {
  if (!e.isPrimary || e.button !== 0 || pointerId !== null) return
  pointerId = e.pointerId
  moved = false
  downX = lastX = e.clientX
  downY = lastY = e.clientY
  tweenTo = null
  canvas.value?.setPointerCapture(e.pointerId)
}

function onMove(e: PointerEvent) {
  if (!e.isPrimary || tweenTo) return
  if (pointerId !== null) {
    if (e.pointerId !== pointerId) return
    const dx = e.clientX - lastX
    const dy = e.clientY - lastY
    lastX = e.clientX
    lastY = e.clientY
    if (Math.abs(e.clientX - downX) + Math.abs(e.clientY - downY) > 4) moved = true
    if (!moved) return
    const k = 180 / (Math.PI * geom().r)
    rot[0] += dx * k
    rot[1] = Math.max(-70, Math.min(70, rot[1] - dy * k))
    hover.value = null
    requestDraw()
    return
  }
  const { x, y } = local(e)
  const hit = hitPin(x, y)
  if (hover.value?.p.key !== hit?.p.key) {
    hover.value = hit
    requestDraw()
  }
  const crabHit = crabPos.front && Math.hypot(crabPos.x - x, crabPos.y - y) < size * 0.05
  canvas.value!.style.cursor = hit || crabHit ? 'pointer' : 'grab'
}

function onUp(e: PointerEvent) {
  if (e.pointerId !== pointerId) return
  if (!moved) {
    const { x, y } = local(e)
    const hit = hitPin(x, y)
    if (hit) emit('select', hit.p)
    else if (crabPos.front && Math.hypot(crabPos.x - x, crabPos.y - y) < size * 0.05) emit('crab')
  }
  endDrag(e)
}

function endDrag(e: PointerEvent) {
  if (pointerId !== e.pointerId) return
  pointerId = null
  idleUntil = performance.now() + 2500
  onLeave()
}

function onLeave() {
  if (pointerId === null && hover.value) {
    hover.value = null
    requestDraw()
  }
}

watch(() => props.paused, syncAnimation)
watch([() => props.points, () => props.dark, () => props.routes], requestDraw)

watch(
  () => props.focus?.seq,
  () => {
    const f = props.focus
    if (!f) return
    const tx = -f.lon
    const ty = Math.max(-55, Math.min(55, -f.lat))
    const dl = ((((tx - rot[0]) % 360) + 540) % 360) - 180
    tweenFrom = [rot[0], rot[1]]
    tweenTo = [rot[0] + dl, ty]
    tweenT = 0
    hover.value = null
    requestDraw()
  },
)

onMounted(async () => {
  resize()
  ro = new ResizeObserver(resize)
  if (wrap.value) ro.observe(wrap.value)
  observer = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
    syncAnimation()
  })
  if (wrap.value) observer.observe(wrap.value)
  document.addEventListener('visibilitychange', syncAnimation)
  motion.addEventListener('change', syncAnimation)
  try {
    const topo = await (await fetch(worldUrl)).json()
    land = feature(topo, topo.objects.land)
    borders = mesh(topo, topo.objects.countries, (a: unknown, b: unknown) => a !== b)
  } catch {
    /* globe still renders as an ocean */
  }
  loaded.value = true
  requestDraw()
  if (import.meta.env.DEV) (window as any).__globe = { rot, pins: () => screenPins, size: () => size }
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  visible = false
  ro?.disconnect()
  observer?.disconnect()
  document.removeEventListener('visibilitychange', syncAnimation)
  motion.removeEventListener('change', syncAnimation)
})
</script>

<template>
  <div ref="wrap" class="globe" :class="{ loaded }">
    <canvas
      ref="canvas"
      class="globe-canvas"
      @pointerdown="onDown"
      @pointermove="onMove"
      @pointerup="onUp"
      @pointercancel="endDrag"
      @lostpointercapture="endDrag"
      @pointerleave="onLeave"
    />
    <div
      v-if="hover"
      class="globe-tip"
      :class="{ below: hover.y < 180 }"
      :style="{
        '--pin-x': `${hover.x}px`,
        '--tip-left': `${Math.max(0, Math.min(size - 220, hover.x - 110))}px`,
        top: `${hover.y}px`,
      }"
    >
      <div class="globe-tip-title"><Icon name="pin" size="18px" />{{ hover.p.label }}</div>
      <div v-for="n in hover.p.nodes.slice(0, 4)" :key="n.uuid" class="globe-tip-row">
        <i :class="n.online ? 'on' : 'off'" />{{ n.name }}
      </div>
      <div v-if="hover.p.nodes.length > 4">另有 {{ hover.p.nodes.length - 4 }} 台</div>
      <div class="globe-tip-hint">点击查看 Log</div>
    </div>
  </div>
</template>

<style scoped>
.globe {
  position: relative;
  width: 100%;
  aspect-ratio: 1;
  opacity: 0;
  transform: scale(0.92);
  z-index: 1;
  transition:
    opacity 0.6s ease,
    transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.globe:has(.globe-tip) {
  z-index: 4;
}
.globe.loaded {
  opacity: 1;
  transform: none;
}
.globe-canvas {
  display: block;
  width: 100%;
  height: 100%;
  cursor: grab;
  touch-action: pan-y;
}
.globe-canvas:active {
  cursor: grabbing;
}
.globe-tip {
  position: absolute;
  left: var(--tip-left);
  width: min(220px, 100%);
  transform: translateY(calc(-100% - 14px));
  padding: 8px 12px;
  background: var(--paper);
  color: var(--text);
  border: 2.5px solid var(--ink);
  border-radius: 14px;
  box-shadow: 0 4px 0 var(--ink);
  pointer-events: none;
  font-size: 13px;
  z-index: 5;
  white-space: nowrap;
}
.globe-tip.below {
  transform: translateY(24px);
}
.globe-tip.below::after {
  top: -9px;
  bottom: auto;
  transform: translateX(-50%) rotate(225deg);
}
.globe-tip::after {
  content: '';
  position: absolute;
  left: clamp(12px, var(--pin-x) - var(--tip-left), 100% - 12px);
  bottom: -9px;
  width: 14px;
  height: 14px;
  background: var(--paper);
  border-right: 2.5px solid var(--ink);
  border-bottom: 2.5px solid var(--ink);
  transform: translateX(-50%) rotate(45deg);
}
.globe-tip-title {
  display: flex;
  align-items: center;
  gap: 4px;
  font-weight: 700;
  overflow: hidden;
  margin-bottom: 4px;
}
.globe-tip-row {
  display: flex;
  align-items: center;
  gap: 6px;
  overflow: hidden;
  text-overflow: ellipsis;
}
.globe-tip-row i {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  border: 1.5px solid var(--ink);
  flex: none;
}
.globe-tip-row i.on {
  background: var(--ok);
}
.globe-tip-row i.off {
  background: #9aa3b5;
}
.globe-tip-hint {
  margin-top: 4px;
  font-size: 11px;
  color: var(--muted);
}
</style>
