<template>
  <footer class="footer-section" ref="footerRef" @mousemove="trackMouse" @mouseleave="resetEyes">
    
    <div class="brutal-marquee" aria-hidden="true">
      <div class="marquee-inner">
        <span>SAY HELLO! • GET IN TOUCH • DEPRESSED HIGH SCHOOLER • NO REMORSE • SAY HELLO! • GET IN TOUCH • DEPRESSED HIGH SCHOOLER • NO REMORSE • </span>
        <span>SAY HELLO! • GET IN TOUCH • DEPRESSED HIGH SCHOOLER • NO REMORSE • SAY HELLO! • GET IN TOUCH • DEPRESSED HIGH SCHOOLER • NO REMORSE • </span>
      </div>
    </div>

    <div class="arc-bg" aria-hidden="true"></div>

    <div class="contact-info anim-1">
      <p class="contact-label">CONTACT :</p>
      
      <a
        href="https://www.instagram.com/depressedhighschooler_official/"
        target="_blank"
        rel="noopener noreferrer"
        class="contact-link"
      >
        <svg class="social-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <rect x="2" y="2" width="20" height="20" rx="5" ry="5"/>
          <circle cx="12" cy="12" r="4"/>
          <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/>
        </svg>
        <span>@DEPRESSEDHIGHSCHOOLER</span>
      </a>

      <a
        href="https://www.youtube.com/@DepressedHighSchooler"
        target="_blank"
        rel="noopener noreferrer"
        class="contact-link"
      >
        <svg class="social-icon" viewBox="0 0 24 24" fill="currentColor">
          <path d="M22.54 6.42a2.78 2.78 0 0 0-1.95-1.96C18.88 4 12 4 12 4s-6.88 0-8.59.46A2.78 2.78 0 0 0 1.46 6.42 29 29 0 0 0 1 12a29 29 0 0 0 .46 5.58 2.78 2.78 0 0 0 1.95 1.96C5.12 20 12 20 12 20s6.88 0 8.59-.46a2.78 2.78 0 0 0 1.96-1.96A29 29 0 0 0 23 12a29 29 0 0 0-.46-5.58z"/>
          <polygon points="9.75 15.02 15.5 12 9.75 8.98 9.75 15.02" fill="black"/>
        </svg>
        <span>DEPRESSED HIGH SCHOOLER</span>
      </a>
    </div>

    <div class="big-text-row anim-2" aria-label="CONTACT US!">

      <span class="striped-text">CONT</span>

      <div class="emoji-face" aria-hidden="true">
        <div class="eye eye--left">
          <div class="pupil" :style="{ transform: `translate(${eyeOffset.left.x}px, ${eyeOffset.left.y}px)` }"></div>
        </div>
        <div class="eye eye--right">
          <div class="pupil" :style="{ transform: `translate(${eyeOffset.right.x}px, ${eyeOffset.right.y}px)` }"></div>
        </div>
        <div class="mouth">
          <svg viewBox="0 0 60 24" fill="none">
            <path d="M6 4 Q30 22 54 4" stroke="#000000" stroke-width="5" stroke-linecap="round" fill="none"/>
            <ellipse cx="30" cy="18" rx="14" ry="7" fill="#ff4a4a" stroke="#000" stroke-width="2"/>
            <ellipse cx="30" cy="14" rx="10" ry="4" fill="#ff4a4a"/>
          </svg>
        </div>
      </div>

      <span class="striped-text">CT US!</span>
    </div>

    <div class="copyright-bar anim-3">
      <p class="copyright">© {{ year }} DEPRESSED HIGH SCHOOLER. ALL RIGHTS RESERVED.</p>
    </div>

  </footer>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

const footerRef = ref(null)
const year = computed(() => new Date().getFullYear())

const MAX_OFFSET = 7 // Ditambah sedikit intensitas jarak pupilnya

const eyeOffset = reactive({
  left:  { x: 0, y: 0 },
  right: { x: 0, y: 0 },
})

function getEyeCenter(side) {
  const footer = footerRef.value
  if (!footer) return { x: 0, y: 0 }
  const emoji = footer.querySelector('.emoji-face')
  if (!emoji) return { x: 0, y: 0 }
  const eyeEl = emoji.querySelector(`.eye--${side}`)
  if (!eyeEl) return { x: 0, y: 0 }
  const rect = eyeEl.getBoundingClientRect()
  return {
    x: rect.left + rect.width  / 2,
    y: rect.top  + rect.height / 2,
  }
}

function trackMouse(e) {
  const mx = e.clientX
  const my = e.clientY
  for (const side of ['left', 'right']) {
    const center = getEyeCenter(side)
    const dx = mx - center.x
    const dy = my - center.y
    const dist = Math.sqrt(dx * dx + dy * dy) || 1
    const factor = Math.min(1, 80 / dist)
    eyeOffset[side].x = (dx / dist) * MAX_OFFSET * factor
    eyeOffset[side].y = (dy / dist) * MAX_OFFSET * factor
  }
}

function resetEyes() {
  eyeOffset.left.x  = 0
  eyeOffset.left.y  = 0
  eyeOffset.right.x = 0
  eyeOffset.right.y = 0
}
</script>

<style scoped>
/* =============================================
   BRUTALIST FOOTER SHELL
   ============================================= */
.footer-section {
  position: relative;
  width: 100%;
  overflow: hidden;
  padding: clamp(4rem, 8vw, 6rem) clamp(1.5rem, 5vw, 5rem) 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  background-color: #ffffff;
  /* Tekstur dot-grid brutal semitransparan */
  background-image: radial-gradient(#000000 1.5px, transparent 1.5px);
  background-size: 30px 30px;
  border-top: 6px solid #000000;
}

/* =============================================
   RUNNING MARQUEE EFFECT
   ============================================= */
.brutal-marquee {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  background: #ffff00;
  border-bottom: 5px solid #000000;
  padding: 0.6rem 0;
  z-index: 20;
  overflow: hidden;
  display: flex;
  white-space: nowrap;
}

.marquee-inner {
  display: flex;
  align-items: center;
  animation: marqueeWalk 25s linear infinite;
}

.marquee-inner span {
  font-family: 'New Amsterdam', sans-serif;
  font-size: 1.3rem;
  font-weight: 900;
  color: #000000;
  letter-spacing: 0.1em;
}

@keyframes marqueeWalk {
  0%   { transform: translateX(0%); }
  100% { transform: translateX(-50%); }
}

/* =============================================
   SOLID BLOCK ARC BACKGROUND
   ============================================= */
.arc-bg {
  position: absolute;
  bottom: -5%;
  left: 50%;
  transform: translateX(-50%);
  width: 115%;
  height: 70%;
  background: #222222; /* Diubah jadi gelap pekat untuk kontras masif */
  border: 6px solid #000000;
  border-radius: 50% 50% 0 0 / 60% 60% 0 0;
  z-index: 0;
  pointer-events: none;
}

/* =============================================
   CONTACT INFO (BRUTAL STAMP BLOCKS)
   ============================================= */
.contact-info {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  margin-bottom: clamp(1rem, 3vw, 2.5rem);
  pointer-events: all;
}

.contact-label {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(1.2rem, 3vw, 1.8rem);
  font-weight: 900;
  color: #000000;
  background: #ffff00;
  padding: 0.1rem 0.6rem;
  border: 3px solid #000000;
  box-shadow: 4px 4px 0px #000000;
  align-self: flex-start;
  letter-spacing: 0.06em;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 2.2vw, 1.3rem);
  font-weight: 900;
  color: #000000;
  background: #ffffff;
  border: 4px solid #000000;
  padding: 0.5rem 1rem;
  box-shadow: 5px 5px 0px #000000;
  text-decoration: none;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease, background-color 0.15s ease;
}

.contact-link:hover {
  background-color: #4db8e8;
  transform: translate(-3px, -3px);
  box-shadow: 8px 8px 0px #000000;
}

.social-icon {
  width: clamp(20px, 2.5vw, 28px);
  height: clamp(20px, 2.5vw, 28px);
  stroke-width: 2.5px;
}

/* =============================================
   BIG TEXT ROW WITH HIGH CONTRAST
   ============================================= */
.big-text-row {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  margin: 1.5rem -2% 0;
  white-space: nowrap;
  pointer-events: none;
}

/* =============================================
   STRIPED CHROMATIC TEXT
   ============================================= */
.striped-text {
  font-family: 'Monoton', cursive;
  font-size: clamp(3.8rem, 12vw, 13rem);
  font-weight: 400;
  line-height: 1;
  color: #ffffff;
  /* Stroke dibuat jauh lebih tebal */
  -webkit-text-stroke: 3px #000000; 
  text-shadow: 6px 6px 0px #000000;
  display: inline-block;
  flex-shrink: 0;
}

/* =============================================
   NEO-BRUTALIST EMOJI FACE
   ============================================= */
.emoji-face {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width:  clamp(4rem, 11vw, 12.5rem);
  height: clamp(4rem, 11vw, 12.5rem);
  background: #ffffff; /* Menggunakan warna merah mencolok */
  border: 5px solid #000000;
  border-radius: 50%;
  position: relative;
  flex-shrink: 0;
  margin: 0 0.15em;
  box-shadow: 8px 8px 0px #000000;
  pointer-events: all;
}

/* Brutal glitch/shake animation saat hover wajah */
.emoji-face:hover {
  animation: brutalShaking 0.15s infinite alternate;
  cursor: grab;
}

@keyframes brutalShaking {
  0% { transform: translate(2px, 1px) rotate(1deg); }
  100% { transform: translate(-1px, -2px) rotate(-1deg); }
}

/* ── X Eyes Structure ── */
.eye {
  width: clamp(14px, 2.2vw, 26px);
  height: clamp(14px, 2.2vw, 26px);
  background: #000000;
  border-radius: 50%;
  position: absolute;
  display: flex;
  align-items: center;
  justify-content: center;
}
.eye::before,
.eye::after {
  content: '';
  position: absolute;
  width: 120%;
  height: 30%;
  background: #000000;
  border-radius: 0px; /* Matikan kelengkungan agar patah/kasar */
}
.eye::before { transform: rotate(45deg); }
.eye::after  { transform: rotate(-45deg); }

.eye--left,
.eye--right { top: 28%; }
.eye--left  { left:  22%; }
.eye--right { right: 22%; }

/* Putih Pupil */
.pupil {
  width: 45%;
  height: 45%;
  background: #ffffff;
  border: 2px solid #000000;
  border-radius: 50%;
  position: absolute;
  transition: transform 0.05s ease-out;
  z-index: 2;
}

/* ── Mouth ── */
.mouth {
  position: absolute;
  bottom: 16%;
  left: 50%;
  transform: translateX(-50%);
  width: 55%;
}
.mouth svg { width: 100%; height: auto; display: block; }

/* =============================================
   COPYRIGHT AREA BAR
   ============================================= */
.copyright-bar {
  position: relative;
  z-index: 2;
  width: 120%;
  margin-left: -5%;
  margin-top: 2rem;
  background: #000000;
  border-top: 4px solid #000000;
}

.copyright {
  text-align: center;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.75rem, 1.5vw, 1.05rem);
  color: #ffffff;
  letter-spacing: 0.15em;
  font-weight: 700;
  text-transform: uppercase;
  padding: 1.5rem 0;
}

/* =============================================
   ENTRANCE ANIMATIONS (BRUTAL SNAP IN)
   ============================================= */
@keyframes brutalPop {
  from { opacity: 0; transform: translateY(35px); }
  to   { opacity: 1; transform: translateY(0); }
}
.anim-1 { animation: brutalPop 0.5s 0.0s cubic-bezier(0.175, 0.885, 0.32, 1.275) both; }
.anim-2 { animation: brutalPop 0.5s 0.15s cubic-bezier(0.175, 0.885, 0.32, 1.275) both; }
.anim-3 { animation: brutalPop 0.5s 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) both; }

/* =============================================
   RESPONSIVE MODIFICATIONS
   ============================================= */
@media (max-width: 768px) {
  .footer-section { padding-top: 5rem; }
  .striped-text {
    font-size: clamp(2.5rem, 14vw, 7rem);
    -webkit-text-stroke: 2px #000000;
    text-shadow: 4px 4px 0px #000000;
  }
  .emoji-face {
    width:  clamp(3.5rem, 14vw, 7rem);
    height: clamp(3.5rem, 14vw, 7rem);
    border-width: 4px;
  }
}

@media (max-width: 480px) {
  .striped-text {
    font-size: clamp(2rem, 15vw, 4.5rem);
    -webkit-text-stroke: 1.5px #000000;
  }
  .big-text-row { margin-top: 2rem; }
  .contact-link { padding: 0.4rem 0.8rem; border-width: 3px; }
}
</style>