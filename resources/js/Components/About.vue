<template>
  <div class="about-page">

    <div class="outer-bg">
      
      <div class="pixel-wave-top">
        <img src="/assets/PixelWave2.png" alt="Wave Transition" class="wave-img">
      </div>

      <div class="inner-card">

        <div class="vision-card anim-1">
          <div id="about-us" class="brutal-badge badge-top-left">EST. 2024</div>
          <h1 class="vision-text">INSPIRING IS OUR VISION.</h1>
        </div>

        <div class="marquee-container anim-marquee">
          <div class="marquee-content">
            DEPRESSED HIGH SCHOOLER • INSPIRING IS OUR VISION • BENGKULU PRIDE • DEPRESSED HIGH SCHOOLER • INSPIRING IS OUR VISION • BENGKULU PRIDE •
          </div>
        </div>

        <div class="dhs-card anim-2">
          <div class="brutal-badge badge-bottom-right">Bengkulu!!</div>
          
          <div class="ghost-wrapper">
            <img src="/assets/DHSFly.png" alt="Ghost" class="ghost-img" />
          </div>

          <div class="dhs-content-wrapper">
            <div class="dhs-left">
              <h2 class="dhs-heading">WHAT IS<br class="desktop-only" /> DHS?</h2>
            </div>

            <div class="dhs-right">
              <p class="dhs-desc">
                DEPRESSED HIGH SCHOOLER IS A COMMUNITY FROM BENGKULU THAT
                FOUNDED BY VOCATIONAL HIGH SCHOOLER 1 IN BENGKULU, THAT VISION IS TO INSPIRE.
                CREATED BY A FEW FRIENDS, EPIK,GALANG,RIZZIQ,RAFFY,YOGA,HAFIDZ AND MANY MORE.
                DEPRESSED HIGH SCHOOLER IS A COMMUNITY THAT FOCUSED ON INSPIRING PEOPLE TO BE BETTER AND TO PURSUE THEIR DREAMS, AND ALSO TO SPREAD POSITIVITY IN BENGKULU.
                <br><br>
                <b class="highlight-text">FREEDOM, INSPIRING, AND FUN ARE THE CORE VALUES OF DHS.</b>
              </p>
            </div>
          </div>
        </div>

        <div class="mission-heading anim-3">
          <span class="mission-black">OUR&nbsp;</span>
          <span class="mission-purple">MISSION&nbsp;</span>
          <span class="mission-black">IS TO</span>
        </div>

        <div class="mission-grid anim-4">

          <div class="mission-card mission-card--purple">
            <div class="mission-icon">
              <img src="/assets/people.png" alt="Influence" class="icon-img">
            </div>
            <p class="mission-label">INFLUENCE</p>
          </div>

          <div class="mission-card mission-card--white">
            <div class="mission-icon">
              <img src="/assets/PeopleCarry.png" alt="Impacting" class="icon-img">
            </div>
            <p class="mission-label mission-label--dark">IMPACTING</p>
          </div>

          <div class="mission-card mission-card--purple">
            <div class="mission-icon">
              <img src="/assets/Seedlings.png" alt="Sustainable" class="icon-img">
            </div>
            <p class="mission-label">SUSTAINABLE</p>
          </div>

        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue';
</script>

<style scoped>
/* =============================================
   CUSTOM TEXT SELECTION
   ============================================= */
::selection {
  background-color: #c026d3;
  color: #ffffff;
}
.mission-black::selection {
  background-color: #4db8e8;
  color: #000000;
}

/* =============================================
   PAGE SHELL
   ============================================= */
.about-page {
  min-height: 100vh;
  display: flex;
  align-items: stretch;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* =============================================
   OUTER BLUE BACKGROUND
   ============================================= */
.outer-bg {
  flex: 1;
  background-color: #4db8e8;
  padding: 0 clamp(1rem, 3vw, 2.5rem) clamp(1rem, 3vw, 2.5rem) clamp(1rem, 3vw, 2.5rem);
  display: flex;
  flex-direction: column;
  position: relative;
  overflow-x: hidden;
}

/* =============================================
   🌊 GRAPHIC: SEAMLESS PIXEL WAVE TOP
   ============================================= */
.pixel-wave-top {
  width: calc(100% + (clamp(1rem, 3vw, 2.5rem) * 2));
  margin-left: calc(clamp(1rem, 3vw, 2.5rem) * -1);
  margin-right: calc(clamp(1rem, 3vw, 2.5rem) * -1);
  margin-bottom: clamp(1rem, 3vw, 2rem);
  line-height: 0;
}

.wave-img {
  width: 100%;
  height: clamp(45px, 7vw, 90px);
  object-fit: cover;
  display: block;
}

/* =============================================
   INNER WHITE CARD
   ============================================= */
.inner-card {
  flex: 1;
  background-color: #ffffff;
  background-image:
    linear-gradient(rgba(0,0,0,0.11) 1.5px, transparent 1.5px),
    linear-gradient(90deg, rgba(0,0,0,0.11) 1.5px, transparent 1.5px);
  background-size: 40px 40px;
  border-radius: 1rem;
  padding: clamp(1.2rem, 4vw, 3rem);
  display: flex;
  flex-direction: column;
  gap: clamp(1.5rem, 3vw, 2.5rem);
  box-shadow: 0 8px 0px rgba(0, 0, 0, 0.15);
}

/* =============================================
   BRUTAL FLOATING BADGES (Z-INDEX UP!)
   ============================================= */
.brutal-badge {
  position: absolute;
  background-color: #fff;
  color: #111;
  border: 3.5px solid #000;
  padding: 0.2rem 0.8rem;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 1.8vw, 1.2rem);
  font-weight: 900;
  letter-spacing: 0.05em;
  box-shadow: 3px 3px 0px #000;
  z-index: 50; /* Dinaikkan agar selalu berada di barisan paling depan */
  pointer-events: none;
}
.badge-top-left {
  top: -16px;
  left: 24px;
  transform: rotate(-4deg);
}
.badge-bottom-right {
  bottom: -18px; /* Diturunkan sedikit agar menabrak garis keluar lebih tegas */
  right: 28px;
  transform: rotate(6deg);
  background-color: #4db8e8;
  color: #fff;
}

/* =============================================
   VISION CARD (OVERFLOW FIXED FOR BADGES)
   ============================================= */
.vision-card {
  position: relative;
  background-color: #4db8e8;
  border-radius: 1.25rem;
  padding: clamp(1.5rem, 4vw, 2.5rem) 1rem;
  text-align: center;
  border: 4px solid #000;
  box-shadow: 6px 6px 0px #000;
  overflow: visible; /* Diubah ke visible agar badge luar tidak terpotong */
  transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275), 
              box-shadow 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

/* Trik Kilatan Mengkilap Baru tanpa merusak overflow badge */
.vision-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -150%;
  width: 50%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  transform: skewX(-20deg);
  pointer-events: none;
  z-index: 5;
}

.vision-card:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0px #000;
}
.vision-card:hover::before {
  left: 150%;
  transition: left 0.6s ease-in-out;
}

.vision-card:active {
  transform: translate(6px, 6px);
  box-shadow: 0px 0px 0px #000;
}

.vision-text {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(2rem, 5.5vw, 4.8rem);
  font-weight: 700;
  color: #fff;
  line-height: 1.1;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  text-shadow: 3px 3px 0px #000;
}

/* =============================================
   INFINITE RETRO MARQUEE
   ============================================= */
.marquee-container {
  background-color: #111;
  color: #fff;
  overflow: hidden;
  white-space: nowrap;
  padding: 0.6rem 0;
  border: 4px solid #000;
  box-shadow: 5px 5px 0px #000;
  border-radius: 0.75rem;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(1.1rem, 2.2vw, 1.7rem);
  letter-spacing: 0.08em;
  position: relative;
  z-index: 10; /* Berada di bawah level badge */
}

.marquee-content {
  display: inline-block;
  animation: marquee 16s linear infinite;
  padding-left: 100%;
}

@keyframes marquee {
  0% { transform: translate3d(0, 0, 0); }
  100% { transform: translate3d(-100%, 0, 0); }
}

/* =============================================
   WHAT IS DHS CARD
   ============================================= */
.dhs-card {
  background-color: #c026d3;
  border-radius: 1.25rem;
  padding: clamp(1.5rem, 4vw, 2.5rem) clamp(1.2rem, 3vw, 2.5rem);
  position: relative;
  overflow: visible; /* Memastikan badge Bengkulu!! melompat keluar dengan aman */
  border: 4px solid #000;
  box-shadow: 6px 6px 0px #000;
}

.dhs-content-wrapper {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: clamp(1.5rem, 3vw, 2.5rem);
  width: 100%;
}

.ghost-wrapper {
  position: absolute;
  left: -1rem;
  bottom: -0.5rem;
  width: clamp(80px, 12vw, 130px);
  z-index: 10;
  animation: float 2.5s ease-in-out infinite;
}

.ghost-img {
  width: 100%;
  height: auto;
  display: block;
}

.dhs-left {
  padding-left: clamp(4.5rem, 13vw, 7.5rem);
  flex: 0 0 auto;
}

.dhs-heading {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(1.8rem, 5vw, 4.5rem);
  font-weight: 700;
  color: #fff;
  line-height: 1;
  text-transform: uppercase;
  letter-spacing: 0.01em;
  text-shadow: 2px 2px 0px #000;
}

.dhs-right {
  flex: 1;
  text-align: left;
  max-width: 62%;
}

.dhs-desc {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.8rem, 1.5vw, 1.1rem);
  font-weight: 700;
  color: #fff;
  line-height: 1.5;
  letter-spacing: 0.03em;
  text-transform: uppercase;
}
.highlight-text {
  color: #ffff00;
}

/* =============================================
   MISSION HEADING
   ============================================= */
.mission-heading {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(2rem, 6vw, 5rem);
  font-weight: 700;
  line-height: 1;
  text-align: left;
  letter-spacing: 0.01em;
  display: flex;
  flex-wrap: wrap;
}

.mission-black  { color: #111; }
.mission-purple { color: #c026d3; }

/* =============================================
   MISSION GRID
   ============================================= */
.mission-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: clamp(0.75rem, 2vw, 1.5rem);
  width: 100%;
}

/* =============================================
   MISSION CARD (BOUNCY HOVER + SHINE)
   ============================================= */
.mission-card {
  position: relative;
  border-radius: 0.75rem;
  padding: clamp(1rem, 3vw, 2rem) clamp(0.75rem, 2vw, 1.5rem);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  aspect-ratio: 1 / 1.1;
  border: 4px solid #000;
  box-shadow: 4px 4px 0px #000;
  overflow: hidden; /* Tetap hidden khusus kartu misi karena tidak punya badge keluar */
  transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275), 
              box-shadow 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.mission-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -150%;
  width: 60%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.35), transparent);
  transform: skewX(-20deg);
  pointer-events: none;
}

.mission-card:hover {
  transform: translate(-3px, -3px);
  box-shadow: 7px 7px 0px #000;
}
.mission-card:hover::before {
  left: 150%;
  transition: left 0.6s ease-in-out;
}

.mission-card:active {
  transform: translate(4px, 4px);
  box-shadow: 0px 0px 0px #000;
}

.mission-card--purple { background-color: #c026d3; }
.mission-card--white  { background-color: #fff; }

.mission-icon {
  width: 60%;
  max-width: 140px;
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.mission-label {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 2vw, 1.6rem);
  font-weight: 700;
  color: #fff;
  letter-spacing: 0.05em;
  text-align: center;
  text-transform: uppercase;
}

.mission-label--dark { color: #111; }

/* =============================================
   KEYFRAMES & ANIMATION
   ============================================= */
@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50%       { transform: translateY(-10px) rotate(3deg); }
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(25px); }
  to   { opacity: 1; transform: translateY(0); }
}

.anim-1 { animation: fadeUp 0.6s 0.05s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-2 { animation: fadeUp 0.6s 0.15s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-3 { animation: fadeUp 0.6s 0.25s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-4 { animation: fadeUp 0.6s 0.35s cubic-bezier(0.19, 1, 0.22, 1) both; }
.anim-marquee { animation: fadeUp 0.6s 0.1s cubic-bezier(0.19, 1, 0.22, 1) both; }

/* =============================================
   RESPONSIVE MODIFICATIONS
   ============================================= */
.desktop-only { display: inline; }

@media (max-width: 768px) {
  .dhs-content-wrapper {
    flex-direction: row;
    align-items: center;
  }
  .desktop-only { display: none; }
  .dhs-right { max-width: 55%; }
  .mission-heading { justify-content: flex-start; }
}

@media (max-width: 480px) {
  .outer-bg { padding: 0 0.75rem 0.75rem 0.75rem; }
  .pixel-wave-top {
    width: calc(100% + 1.5rem);
    margin-left: -0.75rem;
    margin-right: -0.75rem;
    margin-bottom: 1.2rem;
  }
  
  .inner-card { 
    padding: 1.2rem 1rem; 
    gap: 1.5rem; 
  }

  /* 🛠️ CARD WHAT IS DHS RESPONSIVE FIXED */
  .dhs-card {
    padding: 1.5rem 1.2rem 4.5rem 1.2rem;
  }

  .dhs-content-wrapper {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .dhs-left {
    padding-left: 0;
    width: 100%;
  }

  .dhs-heading {
    font-size: 2.3rem;
    line-height: 1.1;
  }

  .dhs-right {
    max-width: 100%;
    text-align: left;
  }

  .dhs-desc {
    font-size: 0.85rem;
    line-height: 1.5;
  }

  /* 👻 RE-POSITION MASKOT HANTU */
  .ghost-wrapper {
    width: 100px !important;
    left: unset;
    right: 0.5rem;
    bottom: -0.5rem;
  }

  /* 📦 STACKED MISSION CARDS */
  .mission-grid {
    grid-template-columns: 1fr !important;
    max-width: 320px;
    margin: 0 auto;
    gap: 1rem;
  }
  
  .mission-card {
    aspect-ratio: unset;
    padding: 1.5rem 1.2rem;
    border-width: 4px;
    box-shadow: 4px 4px 0px #000;
  }
  .mission-card:active {
    transform: translate(4px, 4px) !important;
    box-shadow: 0px 0px 0px #000 !important;
  }
  
  .mission-icon {
    width: 40%;
    max-width: 90px;
    margin-bottom: 0.2rem;
  }

  .mission-label {
    font-size: 1.3rem;
    letter-spacing: 0.05em;
  }

  /* Penyesuaian Posisi Badge untuk Mobile */
  .badge-top-left { top: -12px; left: 12px; }
  .badge-bottom-right { bottom: -14px; right: 12px; }
}
</style>