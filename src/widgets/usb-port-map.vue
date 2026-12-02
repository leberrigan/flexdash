<!-- USB Port Map — shows RPi USB ports and connected radio devices colour-coded by frequency.
     Hub topology (multi-port hubs, Y-splitters) is drawn below the board image.
     Copyright ©2024 sensorgnome contributors, MIT license
-->
<template>
  <div class="usb-map d-flex flex-column w-100" style="position:relative">
    <svg :width="SVG_W" :height="svgH" :viewBox="`0 0 ${SVG_W} ${svgH}`"
         xmlns="http://www.w3.org/2000/svg" style="display:block" class="w-100">

      <!-- RPi reference image embedded at its natural 475×194 size -->
      <image v-if="imageUrl" :href="imageUrl" x="0" y="0" :width="SVG_W" height="194"/>
      <rect v-else x="0" y="0" :width="SVG_W" height="194" fill="#1F2937" rx="4"/>

      <!-- Board section label -->
      <rect x="4" y="4" width="125" height="20" rx="2" fill="white" stroke="#111827" stroke-width="1.5"/>
      <text x="10" y="14" dominant-baseline="middle" font-size="12" font-weight="bold"
            fill="#111827" font-family="'Courier New', Courier, monospace">RPi {{ piModel }} port map</text>

      <!-- Port label overlays — always visible; white+border if empty, coloured if occupied -->
      <g v-for="(pos, portNum) in portPositions" :key="`p${portNum}`">
        <rect
          :x="pos.x" :y="pos.y" :width="pos.w" :height="pos.h" rx="4"
          :fill="portFill(portNum)"
          :fill-opacity="portEmpty(portNum) ? '1' : '0.88'"
          :stroke="portEmpty(portNum) ? 'black' : 'none'"
          :stroke-width="portEmpty(portNum) ? '2' : '0'"
        />
        <!-- Error ring -->
        <rect v-if="isErr(portNum)"
          :x="pos.x" :y="pos.y" :width="pos.w" :height="pos.h" rx="4"
          fill="none" stroke="#EF4444" stroke-width="2.5"
        />
        <!-- Port number -->
        <text
          :x="pos.x + pos.w / 2" :y="pos.y + pos.h * 0.37"
          text-anchor="middle" dominant-baseline="middle"
          font-size="17" font-weight="bold"
          :fill="portEmpty(portNum) ? '#111827' : 'white'"
          font-family="sans-serif">
          {{ portNum }}
        </text>
        <!-- Type code / HUB / blank -->
        <text
          :x="pos.x + pos.w / 2" :y="pos.y + pos.h * 0.72"
          text-anchor="middle" dominant-baseline="middle"
          font-size="14" font-weight="bold"
          :fill="portEmpty(portNum) ? 'rgba(0,0,0,0.6)' : 'rgba(255,255,255,0.85)'"
          font-family="'Courier New', Courier, monospace">
          {{ portLabel2(portNum) }}
        </text>
      </g>

      <!-- Hub sections — top-down bezier fan; one section per hub group -->
      <g v-for="(hub, idx) in sortedHubs" :key="`h${hub.piPath}`"
         :transform="`translate(0, ${PI_H + idx * HUB_H})`">

        <line x1="0" y1="1" :x2="SVG_W" y2="1" stroke="#374151" stroke-width="1"/>

        <!-- Hub section label -->
        <rect x="4" y="2" width="135" height="20" rx="2" fill="white" stroke="#111827" stroke-width="1.5"/>
        <text x="10" y="12" dominant-baseline="middle" font-size="12" font-weight="bold"
              fill="#111827" font-family="'Courier New', Courier, monospace">USB hub port map</text>

        <!-- Input badge: same size and style as Pi port labels -->
        <rect :x="(SVG_W - BOX_W) / 2" y="5" :width="BOX_W" :height="BOX_H" rx="4" fill="#111827"/>
        <text :x="SVG_W / 2" :y="5 + BOX_H * 0.37" text-anchor="middle" dominant-baseline="middle"
              font-size="17" font-weight="bold" fill="white" font-family="sans-serif">
          {{ hub.piLogicalPort }}
        </text>
        <text :x="SVG_W / 2" :y="5 + BOX_H * 0.72" text-anchor="middle" dominant-baseline="middle"
              font-size="14" font-weight="bold" fill="rgba(255,255,255,0.85)"
              font-family="'Courier New', Courier, monospace">HUB</text>

        <!-- Bezier curves + port boxes, fanning downward -->
        <g v-for="(hp, hi) in hub.ports" :key="hp.logicalPort">
          <path :d="hubBezierPath(hi, hub.ports.length)" stroke="#4B5563" stroke-width="2" fill="none"/>
          <g :transform="`translate(${hubBoxX(hi, hub.ports.length)}, 90)`">
            <rect x="0" y="0" :width="BOX_W" :height="BOX_H" rx="4"
                  :fill="devices[hp.logicalPort] ? portFill(hp.logicalPort) : '#FFFFFF'"
                  :fill-opacity="devices[hp.logicalPort] ? '0.88' : '1'"
                  :stroke="devices[hp.logicalPort] ? 'none' : 'black'"
                  :stroke-width="devices[hp.logicalPort] ? '0' : '2'"/>
            <rect v-if="isErr(hp.logicalPort)"
                  x="0" y="0" :width="BOX_W" :height="BOX_H" rx="4"
                  fill="none" stroke="#EF4444" stroke-width="2"/>
            <!-- Port number -->
            <text :x="BOX_W / 2" :y="BOX_H * 0.37" text-anchor="middle" dominant-baseline="middle"
                  font-size="17" font-weight="bold"
                  :fill="devices[hp.logicalPort] ? 'white' : '#111827'"
                  font-family="sans-serif">
              {{ hp.logicalPort }}
            </text>
            <!-- Type code -->
            <text :x="BOX_W / 2" :y="BOX_H * 0.72" text-anchor="middle" dominant-baseline="middle"
                  font-size="14" font-weight="bold"
                  :fill="devices[hp.logicalPort] ? 'rgba(255,255,255,0.85)' : 'rgba(0,0,0,0.6)'"
                  font-family="'Courier New', Courier, monospace">
              {{ devices[hp.logicalPort] ? typeCode(devices[hp.logicalPort].type) : '' }}
            </text>
          </g>
        </g>

      </g><!-- end hub sections -->
    </svg>

    <!-- Info button -->
    <button class="usb-info-btn" @click="show_info=true" title="About this widget">i</button>

    <!-- Info dialog -->
    <v-dialog v-model="show_info" width="60%" max-width="80ex">
      <v-card class="d-flex flex-column">
        <v-card-title class="d-flex align-baseline">
          <span>USB Port Map</span>
          <v-spacer/>
          <v-btn elevation="0" icon @click="show_info=false"><v-icon>mdi-close</v-icon></v-btn>
        </v-card-title>
        <v-card-text>
          <md class="pt-1" style="width:100%">{{ info_text }}</md>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- Colour legend -->
    <div class="d-flex flex-wrap gap-3 px-2 pt-1 pb-1"
         style="font-size:11px; opacity:0.7; gap:12px;">
      <span v-for="item in legend" :key="item.label" class="d-flex align-center" style="gap:4px">
        <svg width="12" height="12" style="flex-shrink:0">
          <rect width="12" height="12" rx="2" :fill="item.color"/>
        </svg>
        {{ item.label }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.usb-map { width: 100%; }
.usb-info-btn {
  position: absolute;
  top: 6px;
  right: 6px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: rgba(17, 24, 39, 0.65);
  color: white;
  border: 1.5px solid rgba(255, 255, 255, 0.45);
  font-size: 13px;
  font-style: italic;
  font-weight: bold;
  font-family: Georgia, serif;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  z-index: 1;
}
.usb-info-btn:hover { background: rgba(17, 24, 39, 0.9); }
</style>

<script>
import md from '/src/components/md.vue'

const SVG_W   = 475
const PI_H    = 194
const HUB_H   = 155   // height per hub section (badge 60px + curves 30px + boxes 55px + margins)
const BOX_W   = 60    // port box width — same as Pi port label overlays
const BOX_H   = 55    // port box height — same as Pi port label overlays
const BOX_GAP = 5     // gap between port boxes

// Port colours. These mirror the COLOR_* block and devPortColor()/devModeLabel() in
// sg-control's dashboard.js, which publishes devices/<port>/color and devices/<port>/mode.
// The published colour wins; these are the fallback for an older sg-control that doesn't
// send one, and they also paint the legend swatches. Keep the hex values in sync with
// sensorgnome-control/src/dashboard.js.
const COLOR_FSK_25   = '#7C3AED'   // 434 MHz FSK (CTT-encoding receivers, 25 kb/s)
const COLOR_FSK_100  = '#C552EF'   // 434 MHz FSK (Lotek-encoding receivers, 100 kb/s)
const COLOR_FSK_XXX  = '#ef5252'   // 434 MHz FSK, encoding unknown — reserved by dashboard.js,
                                   // whose devPortColor() does not currently return it
const COLOR_PPM_166  = '#0D9488'   // 166.380 MHz Lotek PPM
const COLOR_PPM_150  = '#0d9447'   // 150.100 MHz Lotek PPM
const COLOR_PPM_151  = '#14940d'   // 151.500 MHz Lotek PPM
const COLOR_PPM_XXX  = '#6e940d'   // some other PPM frequency
const COLOR_OTHER    = '#6B7280'   // some other connected device
const COLOR_HUB      = '#111827'   // USB hub — widget-only, no dashboard.js equivalent
const COLOR_EMPTY    = '#FFFFFF'   // nothing plugged in — widget-only
const MODE_FSK_100   = 'FSK@100kb/s'
const HEX_RE         = /^#[0-9a-fA-F]{6}$/

// Lotek PPM listening frequencies and the 4 kHz low-side offset the receiver tunes to,
// as in dashboard.js. Each subtraction is exact in IEEE754, so == against a parsed
// frequency is safe.
const LOTEK_FREQS    = [ 166.380, 150.100, 151.500 ]
const LOTEK_OFFSET   = 4e-3

// Pixel positions of port label overlays within each 475×194 board image.
// RPi 3 and 4 have separate images — their Ethernet ports are on opposite sides.
// Calibrate x/y in browser dev tools; w/h are fixed at 60×55.
const PORT_POS = {
  '3': {   // RPi 3B / 3B+: calibrated against rpi3-usb-ports.png
    1: { x: 218, y:   0, w: 60, h: 55 },
    2: { x: 218, y: 105, w: 60, h: 55 },
    3: { x: 367, y:   0, w: 60, h: 55 },
    4: { x: 367, y: 105, w: 60, h: 55 },
  },
  '4': {   // RPi 4B: x/y TBC — calibrate with rpi4-usb-ports.png
    1: { x: 218, y:   0, w: 60, h: 55 },
    2: { x: 218, y: 105, w: 60, h: 55 },
    3: { x: 367, y:   0, w: 60, h: 55 },
    4: { x: 367, y: 105, w: 60, h: 55 },
  },
  '5': {   // RPi 5: x/y TBC — calibrate with rpi5-usb-ports.png
    1: { x: 155, y:   0, w: 60, h: 55 },
    2: { x: 155, y: 105, w: 60, h: 55 },
    3: { x: 310, y:   0, w: 60, h: 55 },
    4: { x: 310, y: 105, w: 60, h: 55 },
  },
}

const TYPE_CODES = {
  'rtlsdr':          'RTL',
  'funcubePro':      'FCD',
  'funcubeProPlus':  'FCD',
  'airspy':          'AM',
  'airspyhf':        'AHF',
  'CTT/CornellRcvr': 'CTT',
  'DigiBabel':       'DB',
  'NanoBabel':       'NB',
  'usbAudio':        'AUD',
}

function parsePortmap(text) {
  const piPorts    = {}
  const hubEntries = []
  for (const raw of (text || '').split('\n')) {
    const m = raw.replace(/#.*/, '').trim().match(/^([\d.]+)\s*->\s*(\d+)$/)
    if (!m) continue
    const parts = m[1].split('.')
    if (parts.length === 2) {
      piPorts[m[1]] = m[2]
    } else if (parts.length >= 3) {
      hubEntries.push({ path: m[1], logPort: m[2], depth: parts.length,
                        piPath: parts[0] + '.' + parts[1] })
    }
  }
  return { piPorts, hubEntries }
}

const DEFAULT_INFO = `\
Shows USB ports on the Raspberry Pi and any connected radio dongles, colour-coded by signal type.

### Colour legend

| Colour | Meaning |
|--------|---------|
| Violet | FSK receiver at 25 kb/s, CTT encoding (433/434 MHz) |
| Magenta | FSK receiver at 100 kb/s, Lotek encoding (DigiBabel) |
| Teal   | PPM receiver on 166.380 MHz |
| Green  | PPM receiver on 150.100 MHz |
| Bright green | PPM receiver on 151.500 MHz |
| Olive  | PPM receiver on some other frequency |
| Grey   | Other connected device |
| Black  | USB hub |
| White  | Empty port |

A **red ring** around a port indicates the device is in an error state.

### Hub sections

When a USB hub is connected to a Pi port, a diagram below the board image shows the hub's
downstream ports and their connected devices, using the same colour coding.
Each hub section is headed by the Pi port number it is plugged into.
`

export default {
  name: 'UsbPortMap',

  components: { md },

  help: `Show RPi USB port layout with connected devices colour-coded by signal type.

Bind \`devices\` to the \`devices\` topic, \`portmap\` to \`portmap_file\`,
and \`model_image\` to \`portmap/refimage\`.

Colours: violet = FSK at 25 kb/s (433/434 MHz), magenta = FSK at 100 kb/s, and a
green shade per Lotek PPM frequency (teal = 166.380, green = 150.100, bright green =
151.500, olive = other); grey = other device, black = hub. A port's colour comes from
\`devices/<port>/color\` when sg-control publishes one.
Empty ports are shown as white with a black border.`,

  props: {
    title:    { type: String, default: 'USB Port Map' },
    devices:  { type: Object, default: () => ({}),
                tip: 'devices dict keyed by logical port number — bind to `devices`' },
    portmap:  { type: String, default: '',
                tip: 'portmap file text — bind to `portmap_file`' },
    model_image: { type: String, default: '/rpi4-usb-ports.png',
                   tip: 'board USB port image URL — bind to `portmap/refimage`' },
    info_text:   { type: String, default: DEFAULT_INFO,
                   tip: 'markdown shown in the info popup (ⓘ button)' },
  },

  data() {
    return {
      SVG_W, PI_H, HUB_H, BOX_W, BOX_H, BOX_GAP,
      show_info: false,
      legend: [
        { color: COLOR_FSK_25,  label: 'FSK 25 kb/s'  },
        { color: COLOR_FSK_100, label: 'FSK 100 kb/s' },
        { color: COLOR_PPM_166, label: 'PPM 166.380'  },
        { color: COLOR_PPM_150, label: 'PPM 150.100'  },
        { color: COLOR_PPM_151, label: 'PPM 151.500'  },
        { color: COLOR_PPM_XXX, label: 'PPM other'    },
        { color: COLOR_OTHER,   label: 'Other device' },
        { color: COLOR_HUB,     label: 'USB hub'      },
      ],
    }
  },

  computed: {
    piModel() {
      return (this.model_image || '').match(/rpi(\d+)-usb-ports/)?.[1] || '4'
    },
    imageUrl() {
      return this.model_image || null
    },
    portPositions() {
      return PORT_POS[this.piModel] || PORT_POS['4']
    },
    topology() {
      return parsePortmap(this.portmap)
    },
    sortedHubs() {
      const { piPorts, hubEntries } = this.topology
      const byPiPath = {}
      for (const [logPort, dev] of Object.entries(this.devices || {})) {
        const pp = dev.port_path || ''
        if (!pp || pp === '--') continue
        const parts = pp.split('.')
        if (parts.length < 3) continue
        const piPath = parts[0] + '.' + parts[1]
        if (!byPiPath[piPath]) byPiPath[piPath] = []
        byPiPath[piPath].push({ logPort, dev, depth: parts.length })
      }
      if (Object.keys(byPiPath).length === 0) return []
      const hubs = []
      for (const [piPath, connected] of Object.entries(byPiPath)) {
        const maxDepth = Math.max(...connected.map(d => d.depth))
        const type = maxDepth >= 4        ? 'dlink'
                   : connected.length <= 2 ? 'splitter'
                   :                         'generic'
        const activeEntries = hubEntries.filter(e => e.piPath === piPath && e.depth === maxDepth)
        const portMap = new Map()
        for (const e of activeEntries) portMap.set(e.logPort, { logicalPort: e.logPort })
        for (const c of connected)     portMap.set(c.logPort, { logicalPort: c.logPort })
        const ports = [...portMap.values()].sort((a, b) => {
          const an = a.logicalPort === '0' ? 100 : Number(a.logicalPort)
          const bn = b.logicalPort === '0' ? 100 : Number(b.logicalPort)
          return an - bn
        })
        hubs.push({ piPath, piLogicalPort: piPorts[piPath] || '?', type, ports })
      }
      return hubs.sort((a, b) => (Number(a.piLogicalPort) || 0) - (Number(b.piLogicalPort) || 0))
    },
    svgH() {
      return PI_H + this.sortedHubs.length * HUB_H
    },
  },

  methods: {
    isHubPort(portNum) {
      return this.sortedHubs.some(h => String(h.piLogicalPort) === String(portNum))
    },

    // True when a Pi port has neither a hub nor a direct device connected
    portEmpty(portNum) {
      return !this.devices[String(portNum)] && !this.isHubPort(portNum)
    },

    portFill(portNum) {
      if (this.isHubPort(portNum)) return COLOR_HUB
      const dev = this.devices[String(portNum)]
      if (!dev) return COLOR_EMPTY
      // sg-control publishes the authoritative colour per port: it knows things that
      // can't be inferred from frequency and type here, such as a DigiBabel's encoding.
      if (HEX_RE.test(dev.color || '')) return dev.color
      // Fall back to deducing it, following devPortColor() in dashboard.js. Mode first:
      // a 100 kb/s FSK device sits in the same 434 MHz band as the 25 kb/s receivers
      // but gets its own colour.
      if (dev.mode === MODE_FSK_100) return COLOR_FSK_100
      const freq = parseFloat(dev.frequency)
      if (!isNaN(freq) && freq > 0) {
        if (freq > 430 && freq < 436) return COLOR_FSK_25
        if (freq === LOTEK_FREQS[0] - LOTEK_OFFSET) return COLOR_PPM_166
        if (freq === LOTEK_FREQS[1] - LOTEK_OFFSET) return COLOR_PPM_150
        if (freq === LOTEK_FREQS[2] - LOTEK_OFFSET) return COLOR_PPM_151
        if (freq > 140 && freq < 200) return COLOR_PPM_XXX
        return COLOR_OTHER
      }
      const t = dev.type || ''
      if (t.startsWith('rtlsdr') || t.startsWith('airspy') || t === 'funcubeProPlus')
        return COLOR_FSK_25
      if (t === 'funcubePro' || t === 'usbAudio')
        return COLOR_PPM_166
      return COLOR_OTHER
    },

    isErr(portNum) {
      return this.devices[String(portNum)]?.state === 'error'
    },

    portLabel2(portNum) {
      if (this.isHubPort(portNum)) return 'HUB'
      const dev = this.devices[String(portNum)]
      return dev ? this.typeCode(dev.type) : ''
    },

    typeCode(type) {
      if (!type) return '???'
      const base = type.split('/')[0]
      const baseLc = base.toLowerCase()
      return TYPE_CODES[base]
        || Object.entries(TYPE_CODES).find(([k]) => k.toLowerCase() === baseLc)?.[1]
        || type.slice(0, 3).toUpperCase()
    },

    // X position of hub port box i (left edge) given total number of boxes
    hubBoxX(portIdx, totalPorts) {
      const totalW = totalPorts * (BOX_W + BOX_GAP) - BOX_GAP
      return Math.round((SVG_W - totalW) / 2) + portIdx * (BOX_W + BOX_GAP)
    },

    // Cubic bezier from the input badge bottom-center down to port box top-center
    hubBezierPath(portIdx, totalPorts) {
      const sx = SVG_W / 2                           // badge bottom-center x
      const sy = 5 + BOX_H                           // badge bottom y = 60
      const ex = this.hubBoxX(portIdx, totalPorts) + BOX_W / 2  // box top-center x
      const ey = 90                                  // box top y
      const cy = (sy + ey) / 2                      // control point y = 75
      return `M ${sx} ${sy} C ${sx} ${cy} ${ex} ${cy} ${ex} ${ey}`
    },
  },
}
</script>
