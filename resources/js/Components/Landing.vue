<template>
  <div>
    <transition name="vault-slide">
      <div v-if="isLoading" class="preloader-vault">
        <div class="glitch-text" :data-text="glitchText">{{ glitchText }}</div>
      </div>
    </transition>

    <div 
      class="grid-bg min-h-screen flex flex-col relative overflow-x-hidden"
      :class="{ 'grid-loaded': !isLoading }"
    >
      <nav class="flex flex-wrap justify-center gap-2 sm:gap-4 pt-6 pb-2 relative z-30 anim-1 sticky top-0 bg-transparent backdrop-blur-[2px]">
        <button
          v-for="item in navItems"
          :key="item.name"
          class="nav-pill text-sm sm:text-base"
          :class="{ 'nav-pill--active': activeNav === item.id }"
          @click="scrollToSection(item.id)"
        >
          {{ item.name }}
        </button>
      </nav>

      <main class="flex-1 flex flex-col items-center justify-center relative pb-24 pt-4 w-full min-h-screen">

        <p class="welcome-text mb-4 sm:mb-2 text-center anim-2">
          # <span class="typing-target">{{ typedWelcome }}</span><span class="cursor-dash">_</span>
        </p>

        <div class="w-full flex flex-col items-center justify-center relative layout-wrapper my-4">
          <div class="title-row anim-3 mb-1 sm:mb-0 relative line-one-container">
            <div class="hashtag z-10">#</div>
            <span class="striped-text text-glitch-hover">DEPRESSED HIGH</span>
          </div>

          <div class="title-row anim-4 relative row-two-padding">
            <div class="ghost-wrapper">
              <img src="/assets/DHSFly.png" alt="Ghost Character" class="w-full h-auto">
            </div>

            <div class="inline-text-wrapper">
              <span class="striped-text">SCH</span>
              <span class="striped-text">O</span>
              
              <div class="emoji-container-inline">
                <img src="/assets/HeadEmoji.png" alt="Heademoji" class="w-full h-full object-contain">
              </div>

              <span class="striped-text">LER</span>
            </div>
          </div>
        </div>

        <div class="explore-section-wrapper mt-12 sm:mt-16 anim-5" ref="exploreWrapper">
          <div class="brutal-arrow brutal-arrow--left" :style="arrowStyleLeft">
            <svg width="100" height="70" viewBox="0 0 100 70" fill="none">
              <path d="M15 15 Q45 25 75 55" stroke="#000" stroke-width="3.5" stroke-linecap="round" fill="none"/>
              <path d="M56 52 L77 56 L68 36" stroke="#000" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
            </svg>
          </div>

          <button class="explore-btn" @click="scrollToSection('about-us')">
            Explore Us
          </button>

          <div class="brutal-arrow brutal-arrow--right" :style="arrowStyleRight">
            <svg width="100" height="70" viewBox="0 0 100 70" fill="none">
              <path d="M85 15 Q55 20 25 55" stroke="#000" stroke-width="3.5" stroke-linecap="round" fill="none"/>
              <path d="M32 36 L23 56 L44 52" stroke="#000" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
            </svg>
          </div>
        </div>

      </main>

      <div class="marquee-footer anim-5">
        <div class="marquee-track">
          <span v-for="n in 4" :key="n">
            DEPRESSED HIGH SCHOOLER • PORTFOLIO • MEMBERS • ARTWORK • 
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// Ganti navItems menjadi array of object agar memuat nama label sekaligus target ID HTML
const navItems = [
  { name: 'About Us', id: 'about-us' },
  { name: 'Portfolio', id: 'portfolio' },
  { name: 'Members', id: 'members' }
]
const activeNav = ref('')

// Preloader Vault System
const isLoading = ref(true)
const glitchText = ref('X$7_K')
const wordsPool = ['DHS', 'ARTISAN', 'BRUTAL', 'DEPRESSED', '10101', 'HIGH', 'EPIK', 'SCHOOLER']

// Typing Effect System
const fullWelcome = 'WELCOME TO'
const typedWelcome = ref('')

// Mouse Tracking System untuk Panah
const exploreWrapper = ref(null)
const mouseX = ref(0)
const mouseY = ref(0)
const wrapperCenter = ref({ x: 0, y: 0 })

// 🚀 FUNGSI UTAMA UNTUK SCROLLING OTOMATIS
function scrollToSection(id) {
  const element = document.getElementById(id)
  if (element) {
    // Set active nav manual saat diklik agar instan merespons sebelum observer mendeteksi
    activeNav.value = id
    
    element.scrollIntoView({
      behavior: 'smooth', // Efek animasi scroll halus
      block: 'start'      // Berhenti tepat di bagian atas section halaman target
    })
  } else {
    console.warn(`Elemen HTML dengan id "${id}" belum dibuat atau belum dimasukkan ke template.`)
  }
}

let glitchInterval
let sectionObserver = null

onMounted(() => {
  let ticks = 0
  glitchInterval = setInterval(() => {
    ticks++
    if (ticks < 12) {
      glitchText.value = wordsPool[Math.floor(Math.random() * wordsPool.length)]
    } else if (ticks === 12) {
      glitchText.value = 'DEPRESSED HIGH SCHOOLER'
    } else if (ticks > 15) {
      clearInterval(glitchInterval)
      isLoading.value = false
      startTypingEffect() 
    }
  }, 100)

  window.addEventListener('mousemove', updateMousePosition)

  // 🎯 DETEKSI MENYALA OTOMATIS SAAT USER SCROLL MANUAL
  sectionObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      // Jika halaman sedang mendominasi layar (> 40% area terlihat)
      if (entry.isIntersecting) {
        activeNav.value = entry.target.id
      }
    })
  }, { 
    rootMargin: '-20% 0px -50% 0px' // Mencegah salah deteksi tabrakan antar section halaman
  })

  // Cari elemen berdasarkan ID navigasi lalu daftarkan ke sistem pengawas observer
  navItems.forEach(item => {
    const el = document.getElementById(item.id)
    if (el) sectionObserver.observe(el)
  })
})

onUnmounted(() => {
  clearInterval(glitchInterval)
  window.removeEventListener('mousemove', updateMousePosition)
  if (sectionObserver) {
    sectionObserver.disconnect()
  }
})

// Fungsi Efek Mengetik
function startTypingEffect() {
  let i = 0
  let typingInterval = setInterval(() => {
    if (i < fullWelcome.length) {
      typedWelcome.value += fullWelcome.charAt(i)
      i++
    } else {
      clearInterval(typingInterval)
    }
  }, 100)
}

function updateMousePosition(e) {
  if (!exploreWrapper.value) return
  const rect = exploreWrapper.value.getBoundingClientRect()
  wrapperCenter.value = {
    x: rect.left + rect.width / 2,
    y: rect.top + rect.height / 2
  }
  mouseX.value = e.clientX
  mouseY.value = e.clientY
}

const arrowStyleLeft = computed(() => {
  const angle = Math.atan2(mouseY.value - wrapperCenter.value.y, mouseX.value - wrapperCenter.value.x) * (180 / Math.PI)
  return { transform: `rotate(${angle - 135}deg) scale(var(--tw-scale-x, 1))` }
})

const arrowStyleRight = computed(() => {
  const angle = Math.atan2(mouseY.value - wrapperCenter.value.y, mouseX.value - wrapperCenter.value.x) * (180 / Math.PI)
  return { transform: `rotate(${angle - 45}deg) scale(var(--tw-scale-x, 1))` }
})
</script>

<style scoped>
/* (Seluruh style bawaan brutalism kamu tetap dipertahankan utuh) */
.preloader-vault {
  position: fixed;
  inset: 0;
  background: #000;
  z-index: 999;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.glitch-text {
  color: #fff;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(2rem, 6vw, 6rem);
  letter-spacing: 0.1em;
  position: relative;
  animation: glitchShake 0.3s linear infinite;
}
.glitch-text::before,
.glitch-text::after {
  content: attr(data-text);
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: #000;
}
.glitch-text::before {
  left: 3px;
  text-shadow: -2px 0 #ff00c1;
  clip: rect(44px, 450px, 56px, 0);
  animation: glitchAnim 1s infinite linear alternate-reverse;
}
.glitch-text::after {
  left: -3px;
  text-shadow: -2px 0 #00fff9, 0 2px #ff00c1;
  clip: rect(85px, 450px, 140px, 0);
  animation: glitchAnim2 1s infinite linear alternate-reverse;
}
.vault-slide-leave-active {
  transition: transform 0.6s cubic-bezier(0.85, 0, 0.15, 1);
}
.vault-slide-leave-to {
  transform: translateY(-100%);
}
.grid-bg {
  background-color: #ffffff;
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 0, 0, 0.05) 1px, transparent 1px);
  background-size: 44px 44px;
  opacity: 0;
  transition: opacity 1s ease-out;
}
.grid-loaded {
  opacity: 1;
}
.line-one-container {
  position: relative;
  display: inline-flex;
  justify-content: center;
}
.hashtag {
  font-family: 'New Amsterdam', sans-serif;
  color: #000;
  user-select: none;
  font-weight: 600;
  position: absolute;
  font-size: 4rem;
  line-height: 0.8;
  top: -2.8rem;
  left: 5%;
}
@media (min-width: 640px) { .hashtag { font-size: 5.5rem; top: -4.2rem; left: 8%; } }
@media (min-width: 768px) { .hashtag { font-size: 7rem; top: -5.2rem; left: 10%; } }
@media (min-width: 1024px) { .hashtag { font-size: 9rem; top: -6.5rem; left: 12%; } }
@media (min-width: 1280px) { .hashtag { font-size: 11rem; top: -8rem; left: 15%; } }

.nav-pill {
  font-family: 'New Amsterdam', sans-serif;
  font-weight: 400;
  font-size: 1.2rem;
  letter-spacing: 0.06em;
  border: 2px solid #000;
  border-radius: 9999px;
  padding: 0.4rem 1.8rem;
  background: #fff;
  color: #000;
  cursor: pointer;
  transition: all 0.15s cubic-bezier(0.19, 1, 0.22, 1);
}
.nav-pill:hover,
.nav-pill--active {
  background: #000;
  color: #fff;
  transform: scale(1.05) translateY(-2px);
  box-shadow: 0 4px 0 #000;
}
.welcome-text {
  font-family: 'New Amsterdam', sans-serif;
  font-weight: 400;
  font-size: clamp(1.4rem, 3vw, 2rem);
  letter-spacing: 0.2em;
  color: #000;
}
.cursor-dash {
  animation: cursorBlink 0.7s infinite steps(2);
}
.layout-wrapper {
  overflow: visible;
}
.title-row {
  display: flex;
  align-items: center;
  justify-content: center;
  white-space: nowrap;
  width: 100%;
}
.inline-text-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.striped-text {
  font-family: 'Monoton', cursive;
  font-size: 2.8rem; 
  font-weight: 400;
  line-height: 1.1;
  letter-spacing: -0.01em;
  color: transparent;
  -webkit-text-stroke: 0.5px #000;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  transition: transform 0.2s ease;
}
.emoji-container-inline {
  display: inline-block;
  width: 3.0rem; 
  height: 3.0rem;
  margin-left: 0.03em;
  margin-right: 0.03em;
  transform: translateY(0.2rem);
  flex-shrink: 0;
  animation: wiggleEffect 3s ease-in-out infinite, imageGlitch 5s infinite steps(1);
}
.row-two-padding {
  padding-top: 0.5rem; 
}
@media (min-width: 640px) {
  .striped-text { font-size: 5.5rem; -webkit-text-stroke: 0.5px #000; line-height: 1.0; }
  .emoji-container-inline { width: 5.0rem; height: 5.0rem; transform: translateY(0.3rem); }
  .row-two-padding { padding-top: 0px; }
}
@media (min-width: 768px) {
  .striped-text { font-size: 5.5rem; -webkit-text-stroke: 1px #000; }
  .emoji-container-inline { width: 6.8rem; height: 6.8rem; transform: translateY(0.9rem); }
}
@media (min-width: 1024px) {
  .striped-text { font-size: 10.5rem; -webkit-text-stroke: 3.5px #000; }
  .emoji-container-inline { width: 9.3rem; height: 9.3rem; transform: translateY(0.5rem); }
}
@media (min-width: 1280px) {
  .striped-text { font-size: 10.5rem; -webkit-text-stroke: 2px #000; }
  .emoji-container-inline { width: 11rem; height: 11rem; transform: translateY(0.6rem); }
}
.text-glitch-hover:hover {
  animation: glitchShake 0.15s linear infinite;
  color: #000;
  -webkit-text-fill-color: #000;
  cursor: cell;
}
.ghost-wrapper {
  position: absolute;
  width: clamp(50px, 14vw, 140px);
  left: 8%; 
  bottom: -45%;
  z-index: 10;
  animation: floatEffect 2.5s ease-in-out infinite;
}
@media (min-width: 640px) { .ghost-wrapper { left: 14%; bottom: -40%; } }
@media (min-width: 768px) { .ghost-wrapper { left: 20%; bottom: -35%; } }
@media (min-width: 1200px) { .ghost-wrapper { left: 24%; bottom: -30%; } }

.explore-section-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  max-width: 650px;
}
.brutal-arrow {
  position: absolute;
  bottom: -10px;
  pointer-events: none;
  transition: transform 0.1s ease-out; 
}
.brutal-arrow--left { left: 10px; }
.brutal-arrow--right { right: 10px; }

@media (max-width: 400px) {
  .brutal-arrow--left { left: -25px; --tw-scale-x: 0.65; transform: scale(0.65); }
  .brutal-arrow--right { right: -25px; --tw-scale-x: 0.65; transform: scale(0.65); }
}
@media (min-width: 401px) and (max-width: 768px) {
  .brutal-arrow--left { left: -5px; --tw-scale-x: 0.8; transform: scale(0.8); }
  .brutal-arrow--right { right: -5px; --tw-scale-x: 0.8; transform: scale(0.8); }
}
.explore-btn {
  font-family: 'New Amsterdam', sans-serif;
  font-weight: 400;
  font-size: clamp(1.4rem, 3vw, 2rem);
  letter-spacing: 0.05em;
  border: 3.5px solid #000;
  border-radius: 0px; 
  padding: 0.5rem 3rem;
  background: #fff;
  color: #000;
  cursor: pointer;
  z-index: 20;
  transition: transform 0.1s ease, box-shadow 0.1s ease, background 0.12s;
}
@media (min-width: 768px) {
  .explore-btn { border: 4.5px solid #000; padding: 0.6rem 4.5rem; }
}
.explore-btn:hover {
  background: #000;
  color: #fff;
  transform: translate(-4px, -4px);
  box-shadow: 4px 4px 0px #000;
}
.explore-btn:active { transform: translate(0px, 0px); box-shadow: 0px 0px 0px #000; }

.marquee-footer {
  overflow: hidden;
  white-space: nowrap;
  width: 100vw;
  background: #000;
  color: #fff;
  padding: 0.6rem 0;
  font-family: 'New Amsterdam', sans-serif;
  font-size: 1.4rem;
  letter-spacing: 0.12em;
  position: absolute;
  bottom: 0;
  left: 0;
  z-index: 40;
  border-top: 2px solid #000;
  box-shadow: 0 -4px 0 rgba(0,0,0,0.1);
}
.marquee-track { display: inline-block; white-space: nowrap; animation: marqueeRun 20s linear infinite; }

@keyframes marqueeRun { 0% { transform: translate3d(0, 0, 0); } 100% { transform: translate3d(-50%, 0, 0); } }
@keyframes cursorBlink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }
@keyframes floatEffect { 0%, 100% { transform: translateY(0px) rotate(0deg); } 50% { transform: translateY(-14px) rotate(-5deg); } }
@keyframes wiggleEffect { 0%, 100% { transform: rotate(-5deg) translateY(0); } 50% { transform: rotate(5deg) translateY(-4px); } }
@keyframes glitchShake { 0% { transform: translate(0, 0) } 20% { transform: translate(-2px, 2px) } 40% { transform: translate(-2px, -2px) } 60% { transform: translate(2px, 2px) } 80% { transform: translate(2px, -2px) } 100% { transform: translate(0, 0) } }
@keyframes imageGlitch { 0%, 94%, 100% { filter: none; transform: scale(1) rotate(-5deg); } 95% { filter: hue-rotate(90deg) saturate(2); transform: scale(1.1) skewX(10deg); } 97% { filter: invert(1); transform: scale(0.95); } }
@keyframes glitchAnim { 0% { clip: rect(31px, 9999px, 94px, 0); } 10% { clip: rect(112px, 9999px, 76px, 0); } 20% { clip: rect(85px, 9999px, 5px, 0); } 30% { clip: rect(27px, 9999px, 115px, 0); } 40% { clip: rect(73px, 9999px, 29px, 0); } 50% { clip: rect(118px, 9999px, 142px, 0); } 60% { clip: rect(4px, 9999px, 50px, 0); } 70% { clip: rect(67px, 9999px, 123px, 0); } 80% { clip: rect(91px, 9999px, 19px, 0); } 90% { clip: rect(135px, 9999px, 66px, 0); } 100% { clip: rect(22px, 9999px, 104px, 0); } }
@keyframes glitchAnim2 { 0% { clip: rect(76px, 9999px, 116px, 0); } 11% { clip: rect(4px, 9999px, 60px, 0); } 22% { clip: rect(122px, 9999px, 25px, 0); } 33% { clip: rect(9px, 9999px, 85px, 0); } 44% { clip: rect(141px, 9999px, 44px, 0); } 55% { clip: rect(62px, 9999px, 108px, 0); } 66% { clip: rect(11px, 9999px, 131px, 0); } 77% { clip: rect(88px, 9999px, 3px, 0); } 88% { clip: rect(53px, 9999px, 148px, 0); } 100% { clip: rect(97px, 9999px, 71px, 0); } }
@keyframes fadeUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }

.anim-1 { animation: fadeUp 0.6s 0.1s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-2 { animation: fadeUp 0.6s 0.2s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-3 { animation: fadeUp 0.6s 0.3s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-4 { animation: fadeUp 0.6s 0.4s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-5 { animation: fadeUp 0.6s 0.5s cubic-bezier(0.19, 1, 0.22, 1) both; }
</style>