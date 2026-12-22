<script setup lang="ts">
import { computed, nextTick, reactive, ref } from 'vue';
import type { ExperienceArea, ExperienceItem } from '../../data/experience';

const props = defineProps<{
  experiences: ExperienceItem[];
}>();

type AreaId = Exclude<ExperienceArea, 'all'>;

/** Metro lines, top to bottom. Labels match the filters the page used before. */
const areas: { id: AreaId; label: string }[] = [
  { id: 'ai', label: 'IA & Agentes' },
  { id: 'backend', label: 'Backend' },
  { id: 'frontend', label: 'Frontend' },
  { id: 'cloud', label: 'Cloud & DevOps' },
  { id: 'leadership', label: 'Liderazgo & Mentoría' },
];
const areaLabel = (id: AreaId) => areas.find((a) => a.id === id)?.label ?? id;

/** The data is newest-first; the metro reads left to right in time. */
const roles = computed(() => [...props.experiences].reverse());
const isCurrent = (item: ExperienceItem) => item.period.includes('Presente');
const startYear = (item: ExperienceItem) => item.period.match(/\d{4}/)?.[0] ?? '';
const startLabel = (item: ExperienceItem) => item.period.split(' – ')[0] ?? item.period;
/** Two short lines for the station label: first word, then the rest. */
const stationLines = (company: string) => {
  const [first, ...rest] = company.split(' ');
  return rest.length ? [first ?? company, rest.join(' ')] : [company];
};
/** "Title: detail" achievements render the title in bold. */
const splitAchievement = (text: string) => {
  const i = text.indexOf(':');
  return i > 0 && i < 60 ? { title: text.slice(0, i), body: text.slice(i + 1) } : { title: '', body: text };
};

// ---------- Geometry (SVG user units) ----------
const W = 980;
const PAD_L = 62;
const PAD_R = 68;
const TOP = 110;
const GAP = 52;
const H = TOP + GAP * (areas.length - 1) + 80;
const step = computed(() => (W - PAD_L - PAD_R) / Math.max(1, roles.value.length - 1));
const x = (i: number) => PAD_L + i * step.value;
const y = (area: AreaId) => TOP + areas.findIndex((a) => a.id === area) * GAP;
const sortedAreas = (item: ExperienceItem) => [...item.area].sort((a, b) => y(a) - y(b));

const tracks = computed(() =>
  areas.map((area, order) => {
    const idx = roles.value.flatMap((r, i) => (r.area.includes(area.id) ? [i] : []));
    const x1 = x(idx[0] ?? 0);
    const x2 = x(idx[idx.length - 1] ?? 0);
    return { ...area, x1, x2, y: y(area.id), length: Math.max(1, x2 - x1), order };
  }),
);

// ---------- State ----------
const active = reactive(new Set<AreaId>(areas.map((a) => a.id)));
const open = reactive(new Set<string>(props.experiences.filter(isCurrent).map((e) => e.id)));
const rowButtons = ref<HTMLButtonElement[]>([]);
const stations = ref<SVGGElement[]>([]);

const isVisible = (item: ExperienceItem) => item.area.some((a) => active.has(a));
const visibleCount = computed(() => roles.value.filter(isVisible).length);
const areaCount = (id: AreaId) => props.experiences.filter((e) => e.area.includes(id)).length;

function toggleArea(id: AreaId) {
  // At least one line stays on, so the map never goes blank.
  if (active.has(id) && active.size > 1) active.delete(id);
  else active.add(id);
}

function toggleRow(id: string, force?: boolean) {
  const next = force ?? !open.has(id);
  if (next) open.add(id);
  else open.delete(id);
}

async function pickStation(index: number) {
  const item = roles.value[index];
  if (!item) return;
  toggleRow(item.id, true);
  await nextTick();
  const row = rowButtons.value[index];
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  row?.scrollIntoView({ behavior: reduced ? 'auto' : 'smooth', block: 'start' });
  row?.focus({ preventScroll: true });
}

function onStationKey(event: KeyboardEvent, index: number) {
  if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault();
    void pickStation(index);
  } else if (event.key === 'ArrowRight' || event.key === 'ArrowLeft') {
    event.preventDefault();
    const next = Math.min(roles.value.length - 1, Math.max(0, index + (event.key === 'ArrowRight' ? 1 : -1)));
    stations.value[next]?.focus();
  }
}

function collapseAll() {
  open.clear();
}
</script>

<template>
  <div class="career-metro space-y-6">
    <!-- Line legend doubles as the area filter -->
    <div class="flex flex-wrap gap-2" role="group" aria-label="Filtrar trayectoria por área">
      <button
        v-for="area in areas"
        :key="area.id"
        type="button"
        class="legend-btn"
        :style="{ '--line': `var(--line-${area.id})` }"
        :aria-pressed="active.has(area.id)"
        @click="toggleArea(area.id)"
      >
        <span class="legend-swatch" aria-hidden="true"></span>
        {{ area.label }}
        <span class="text-[10px] text-[var(--text-secondary)]">{{ areaCount(area.id) }}</span>
      </button>
    </div>

    <!-- Metro map: lines are areas, stations are roles -->
    <div class="board">
      <svg :viewBox="`0 0 ${W} ${H}`" role="group" aria-label="Mapa de trayectoria profesional 2017 a hoy">
        <g v-for="track in tracks" :key="track.id" :class="['track', { 'is-dim': !active.has(track.id) }]">
          <line
            :x1="track.x1"
            :x2="track.x2"
            :y1="track.y"
            :y2="track.y"
            stroke-width="7"
            stroke-linecap="round"
            :style="{
              stroke: `var(--line-${track.id})`,
              strokeDasharray: track.length,
              strokeDashoffset: track.length,
              animationDelay: `${track.order * 0.2}s`,
            }"
          />
        </g>

        <g
          v-for="(item, i) in roles"
          :key="item.id"
          ref="stations"
          :class="['station', { 'is-dim': !isVisible(item) }]"
          tabindex="0"
          role="button"
          :aria-pressed="open.has(item.id)"
          :aria-label="`${item.period}: ${item.role} en ${item.company}. Ver detalle`"
          :style="{ animationDelay: `${0.8 + i * 0.1}s` }"
          @click="pickStation(i)"
          @keydown="onStationKey($event, i)"
        >
          <rect class="hit" :x="x(i) - 45" y="10" width="90" :height="H - 10" />
          <line :x1="x(i)" :x2="x(i)" y1="66" :y2="y(sortedAreas(item)[0]!) - 18" class="drop" stroke-dasharray="2 4" />
          <rect
            class="ring"
            :x="x(i) - 16"
            :y="y(sortedAreas(item)[0]!) - 16"
            width="32"
            :height="y(sortedAreas(item).at(-1)!) - y(sortedAreas(item)[0]!) + 32"
            rx="16"
          />
          <rect
            class="cap"
            :x="x(i) - 11"
            :y="y(sortedAreas(item)[0]!) - 11"
            width="22"
            :height="y(sortedAreas(item).at(-1)!) - y(sortedAreas(item)[0]!) + 22"
            rx="11"
          />
          <circle
            v-for="area in sortedAreas(item)"
            :key="area"
            :cx="x(i)"
            :cy="y(area)"
            r="5"
            :style="{ fill: `var(--line-${area})` }"
          />
          <text
            v-for="(line, k) in stationLines(item.company)"
            :key="k"
            class="label"
            :x="x(i)"
            :y="36 + k * 18"
            text-anchor="middle"
          >
            {{ line }}
          </text>
          <text class="year" :x="x(i)" :y="H - 26" text-anchor="middle">{{ startYear(item) }}</text>
          <circle
            v-if="isCurrent(item)"
            class="ping"
            :cx="x(i)"
            :cy="y(sortedAreas(item)[0]!)"
            r="16"
            fill="none"
            stroke-width="2"
          />
        </g>
      </svg>
    </div>

    <div class="flex items-center justify-between pt-4 text-xs font-mono text-[var(--text-secondary)]">
      <span>Mostrando {{ visibleCount }} de {{ experiences.length }} experiencias</span>
      <button
        type="button"
        class="text-[var(--text-link)] hover:underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--border-focus)] rounded cursor-pointer"
        @click="collapseAll"
      >
        Contraer todo
      </button>
    </div>

    <!-- Expandable rows: the full detail of each role -->
    <ol class="border-t border-[var(--border-base)]" aria-label="Roles en orden cronológico">
      <li v-for="(item, i) in roles" v-show="isVisible(item)" :key="item.id" class="row-item">
        <h3 class="m-0">
          <button
            :id="`role-row-${item.id}`"
            ref="rowButtons"
            type="button"
            class="row"
            :aria-expanded="open.has(item.id)"
            :aria-controls="`role-panel-${item.id}`"
            @click="toggleRow(item.id)"
          >
            <span class="font-mono text-xs text-[var(--text-secondary)]">{{ startLabel(item) }}</span>
            <span class="text-sm sm:text-base">
              <span class="font-display font-bold text-[var(--text-primary)]">{{ item.role }}</span>
              <span class="text-[var(--text-secondary)]"> · {{ item.company }}</span>
            </span>
            <span class="dots" aria-hidden="true">
              <i v-for="area in item.area" :key="area" :style="{ background: `var(--line-${area})` }"></i>
            </span>
            <svg class="chevron" viewBox="0 0 24 24" aria-hidden="true"><path d="m6 9 6 6 6-6" /></svg>
          </button>
        </h3>

        <div
          v-show="open.has(item.id)"
          :id="`role-panel-${item.id}`"
          role="region"
          :aria-labelledby="`role-row-${item.id}`"
          class="panel"
        >
          <p class="font-mono text-xs text-[var(--text-secondary)]">{{ item.period }} · {{ item.location }}</p>

          <div class="flex flex-wrap gap-1.5">
            <span v-for="area in item.area" :key="area" class="area-chip" :style="{ '--line': `var(--line-${area})` }">
              {{ areaLabel(area) }}
            </span>
          </div>

          <ul class="space-y-2.5 text-sm text-[var(--text-secondary)] font-sans leading-relaxed">
            <li v-for="(achievement, idx) in item.achievements" :key="idx" class="flex items-start gap-2.5">
              <span class="bullet select-none shrink-0" aria-hidden="true">›</span>
              <span>
                <strong v-if="splitAchievement(achievement).title" class="font-medium text-[var(--text-primary)]"
                  >{{ splitAchievement(achievement).title }}:</strong
                >{{ splitAchievement(achievement).body }}
              </span>
            </li>
          </ul>

          <div class="flex flex-wrap gap-1.5 items-center pt-4 border-t border-[var(--border-base)]">
            <span class="text-[10px] font-mono text-[var(--text-secondary)] uppercase tracking-wider mr-1">Stack:</span>
            <span
              v-for="tech in item.stack"
              :key="tech"
              class="inline-flex items-center rounded-md px-2 py-0.5 text-xs font-mono bg-[var(--bg-subtle)] text-[var(--text-primary)] border border-[var(--border-base)]"
            >
              {{ tech }}
            </span>
          </div>
        </div>
      </li>
    </ol>
  </div>
</template>

<style scoped>
/* Line colours map each area to an existing theme token (no new tokens). */
.career-metro {
  --line-ai: var(--color-hummingbird);
  --line-backend: var(--color-jade);
  --line-frontend: var(--color-sun);
  --line-cloud: var(--color-text-muted);
  --line-leadership: var(--color-text);
}
:global([data-theme='light'] .career-metro) {
  --line-ai: var(--color-link);
  --line-backend: var(--color-sun-text);
  --line-frontend: var(--color-blood);
  --line-cloud: var(--color-text-muted);
  --line-leadership: var(--color-sun);
}

.legend-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.8rem;
  border: 1px solid var(--border-base);
  border-radius: var(--radius-full);
  background: var(--bg-surface);
  color: var(--text-primary);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  cursor: pointer;
  transition:
    opacity 0.2s,
    border-color 0.2s;
}
.legend-btn[aria-pressed='true'] {
  border-color: var(--line);
}
.legend-btn[aria-pressed='false'] {
  opacity: 0.45;
}
.legend-btn:focus-visible {
  outline: 2px solid var(--border-focus);
  outline-offset: 2px;
}
.legend-swatch {
  width: 18px;
  height: 5px;
  border-radius: 3px;
  background: var(--line);
}

.board {
  overflow-x: auto;
  border: 1px solid var(--border-base);
  border-radius: var(--radius-xl);
  background: var(--bg-surface);
}
.board svg {
  display: block;
  width: 100%;
  min-width: 760px;
  height: auto;
}

.track {
  transition: opacity 0.3s ease-out;
}
.track line {
  animation: draw 1.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}
.is-dim {
  opacity: 0.12;
}

.station {
  cursor: pointer;
  outline: none;
  opacity: 0;
  animation: station-in 0.4s ease-out forwards;
}
@keyframes station-in {
  to {
    opacity: 1;
  }
}
.station.is-dim {
  animation: none;
  opacity: 0.12;
}
.hit {
  fill: transparent;
}
.drop {
  stroke: var(--text-secondary);
  opacity: 0.5;
}
.cap {
  fill: var(--bg-primary);
  stroke: var(--text-primary);
  stroke-width: 2.5;
  transition: stroke 0.2s;
}
.ring {
  fill: none;
  stroke: var(--border-focus);
  stroke-width: 2.5;
  opacity: 0;
  transition: opacity 0.2s;
}
.station:hover .ring,
.station:focus-visible .ring,
.station[aria-pressed='true'] .ring {
  opacity: 1;
}
.station[aria-pressed='true'] .cap {
  stroke: var(--accent-primary);
}
.label {
  fill: var(--text-primary);
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 14px;
}
.year {
  fill: var(--text-secondary);
  font-family: var(--font-mono);
  font-size: 13px;
}
.ping {
  stroke: var(--accent-primary);
  transform-box: fill-box;
  transform-origin: center;
  opacity: 0;
  animation: ping 2.4s 2.4s ease-out infinite;
}
@keyframes ping {
  0% {
    opacity: 0.9;
    transform: scale(0.6);
  }
  100% {
    opacity: 0;
    transform: scale(1.9);
  }
}

.row-item {
  border-bottom: 1px solid var(--border-base);
  scroll-margin-top: 5rem;
}
.row {
  display: grid;
  grid-template-columns: 7rem 1fr auto 1.25rem;
  gap: 1rem;
  align-items: center;
  width: 100%;
  padding: 0.85rem 0.5rem;
  text-align: left;
  cursor: pointer;
  transition: background-color 0.2s;
}
.row:hover,
.row[aria-expanded='true'] {
  background: var(--bg-subtle);
}
.row:focus-visible {
  outline: 2px solid var(--border-focus);
  outline-offset: -2px;
}
.dots {
  display: flex;
  gap: 4px;
}
.dots i {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.chevron {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: var(--text-secondary);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}
.row[aria-expanded='true'] .chevron {
  transform: rotate(180deg);
}

.panel {
  display: grid;
  gap: 1.1rem;
  padding: 0.4rem 0.5rem 1.6rem 8.5rem;
}
.panel > * {
  animation: panel-in 0.3s cubic-bezier(0.16, 1, 0.3, 1) both;
}
.panel > *:nth-child(2) {
  animation-delay: 0.05s;
}
.panel > *:nth-child(3) {
  animation-delay: 0.1s;
}
@keyframes panel-in {
  from {
    opacity: 0;
    transform: translateY(-6px);
  }
}
.area-chip {
  padding: 0.1rem 0.55rem;
  border: 1px solid var(--line);
  border-radius: var(--radius-full);
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--text-primary);
}
.bullet {
  color: var(--accent-primary);
  font-weight: 700;
}
:global([data-theme='light'] .career-metro .bullet) {
  color: var(--text-warning);
}

@media (max-width: 700px) {
  .row {
    grid-template-columns: 4.5rem 1fr 1.25rem;
  }
  .dots {
    display: none;
  }
  .panel {
    padding-left: 0.5rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .track line {
    animation: none;
    stroke-dashoffset: 0 !important;
  }
  .station {
    animation: none;
    opacity: 1;
  }
  .ping,
  .panel > * {
    animation: none;
  }
}
</style>
