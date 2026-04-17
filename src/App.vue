<template>
  <div class="page">
    <div class="header">
      <div class="title">Память</div>
      <div class="subtitle">Найди все пары</div>
    </div>

    <div class="stats">
      <div class="stat">
        <div class="stat-val">{{ moves }}</div>
        <div class="stat-label">ходов</div>
      </div>
      <div class="stat">
        <div class="stat-val">{{ timeStr }}</div>
        <div class="stat-label">время</div>
      </div>
      <div class="stat">
        <div class="stat-val">{{ matched }}/{{ total }}</div>
        <div class="stat-label">пары</div>
      </div>
    </div>

    <div class="grid" :class="'grid-' + cols">
      <div
        v-for="card in cards"
        :key="card.id"
        class="card"
        :class="{
          flipped: card.flipped,
          matched: card.matched,
          wrong: card.wrong
        }"
        @click="flip(card)"
      >
        <div class="card-inner">
          <div class="card-back"></div>
          <div class="card-front">{{ card.symbol }}</div>
        </div>
      </div>
    </div>

    <div class="win-banner" v-if="won">
      <div class="win-title">Отлично!</div>
      <div class="win-sub">{{ moves }} ходов · {{ timeStr }}</div>
    </div>

    <div class="controls">
      <button class="btn" @click="setSize(4)" :class="{ active: cols === 4 }">4×4</button>
      <button class="btn" @click="setSize(6)" :class="{ active: cols === 6 }">4×6</button>
      <button class="btn restart" @click="init">Заново</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

const SYMBOLS_4 = ['🌊','🌿','🔥','⚡','🌙','🌸','🍄','🦋']
const SYMBOLS_6 = [...SYMBOLS_4, '🐚','🌈','🍀','❄️']

const cols = ref(4)
const cards = ref([])
const moves = ref(0)
const seconds = ref(0)
const won = ref(false)
let timer = null
let first = null
let second = null
let locked = false

const total = computed(() => cards.value.length / 2)
const matched = computed(() => cards.value.filter(c => c.matched).length / 2)
const timeStr = computed(() => {
  const m = Math.floor(seconds.value / 60)
  const s = seconds.value % 60
  return `${m}:${String(s).padStart(2,'0')}`
})

function shuffle(arr) {
  const a = [...arr]
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]]
  }
  return a
}

function init() {
  clearInterval(timer)
  const syms = cols.value === 4 ? SYMBOLS_4 : SYMBOLS_6
  const pairs = shuffle([...syms, ...syms])
  cards.value = pairs.map((symbol, i) => ({
    id: i, symbol, flipped: false, matched: false, wrong: false
  }))
  moves.value = 0
  seconds.value = 0
  won.value = false
  first = null
  second = null
  locked = false
  timer = setInterval(() => { if (!won.value) seconds.value++ }, 1000)
}

function setSize(n) {
  cols.value = n
  init()
}

function flip(card) {
  if (locked || card.flipped || card.matched) return
  card.flipped = true

  if (!first) { first = card; return }
  second = card
  locked = true
  moves.value++

  if (first.symbol === second.symbol) {
    first.matched = true
    second.matched = true
    first = null; second = null
    locked = false
    if (cards.value.every(c => c.matched)) {
      won.value = true
      clearInterval(timer)
    }
  } else {
    first.wrong = true
    second.wrong = true
    setTimeout(() => {
      first.flipped = false; first.wrong = false
      second.flipped = false; second.wrong = false
      first = null; second = null
      locked = false
    }, 900)
  }
}

onUnmounted(() => clearInterval(timer))
init()
</script>

<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'DM Sans', sans-serif;
  background: #0a0a0f;
  color: #f0ede8;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 40px 16px 80px;
}

.page { width: 100%; max-width: 520px; display: flex; flex-direction: column; align-items: center; gap: 28px; }

.header { text-align: center; }
.title { font-family: 'DM Serif Display', serif; font-size: 42px; line-height: 1; }
.subtitle { font-size: 13px; color: rgba(240,237,232,0.3); margin-top: 4px; letter-spacing: 0.08em; }

.stats { display: flex; gap: 40px; }
.stat { text-align: center; }
.stat-val { font-family: 'DM Serif Display', serif; font-size: 32px; line-height: 1; }
.stat-label { font-size: 11px; color: rgba(240,237,232,0.25); text-transform: uppercase; letter-spacing: 0.1em; margin-top: 2px; }

.grid { display: grid; gap: 10px; width: 100%; }
.grid-4 { grid-template-columns: repeat(4, 1fr); }
.grid-6 { grid-template-columns: repeat(6, 1fr); }

.card {
  aspect-ratio: 1;
  cursor: pointer;
  perspective: 600px;
}
.card-inner {
  width: 100%; height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.4s cubic-bezier(.4,0,.2,1);
  border-radius: 12px;
}
.card.flipped .card-inner,
.card.matched .card-inner { transform: rotateY(180deg); }

.card-back, .card-front {
  position: absolute;
  width: 100%; height: 100%;
  border-radius: 12px;
  backface-visibility: hidden;
  display: flex; align-items: center; justify-content: center;
}
.card-back {
  background: #1a1a28;
  border: 1px solid rgba(255,255,255,0.08);
}
.card-back::after {
  content: '';
  width: 40%;
  height: 40%;
  border-radius: 4px;
  border: 1px solid rgba(255,255,255,0.08);
}
.card-front {
  background: #22223a;
  border: 1px solid rgba(255,255,255,0.12);
  transform: rotateY(180deg);
  font-size: clamp(18px, 5vw, 32px);
}
.card.matched .card-front {
  background: #1a2e1e;
  border-color: #4caf72;
}
.card.wrong .card-front {
  background: #2e1a1a;
  border-color: #e8433a;
}

.win-banner {
  text-align: center;
  animation: pop 0.4s cubic-bezier(.4,0,.2,1);
}
@keyframes pop { from { transform: scale(0.8); opacity: 0; } to { transform: scale(1); opacity: 1; } }
.win-title { font-family: 'DM Serif Display', serif; font-size: 36px; color: #4caf72; }
.win-sub { font-size: 14px; color: rgba(240,237,232,0.4); margin-top: 4px; }

.controls { display: flex; gap: 10px; }
.btn {
  padding: 10px 22px;
  border-radius: 100px;
  border: 1px solid rgba(255,255,255,0.1);
  background: transparent;
  color: rgba(240,237,232,0.5);
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.15s;
}
.btn:hover { border-color: rgba(255,255,255,0.25); color: #f0ede8; }
.btn.active { border-color: #f0ede8; color: #f0ede8; background: rgba(255,255,255,0.06); }
.btn.restart { border-color: rgba(255,255,255,0.15); color: #f0ede8; }
.btn.restart:hover { background: rgba(255,255,255,0.08); }
</style>
