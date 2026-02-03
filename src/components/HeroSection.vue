<template>
  <section class="hero">
    <div class="hero-container">
      <!-- LEFT CONTENT -->
      <div class="hero-text">
        <span class="hero-subtitle">Welcome to Chairy</span>

        <h1 class="hero-title">Best Furniture Collection For Your Interior</h1>

        <button class="hero-btn">
          Shop Now
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
            <path d="M5 12h14" stroke="white" stroke-width="2" />
            <path d="M13 5l7 7-7 7" stroke="white" stroke-width="2" />
          </svg>
        </button>
      </div>

      <!-- RIGHT IMAGE -->
      <div class="hero-image-wrapper">
        <div class="hero-bg-circle"></div>

        <div class="hero-image-viewport">
          <div class="hero-image-track" :style="{ transform: `translateX(-${current * 100}%)` }">
            <img
              v-for="(slide, i) in slides"
              :key="i"
              :src="slide.image"
              class="hero-image"
              alt="Chair"
            />
          </div>
        </div>

        <div class="discount-badge">
          <p class="percentage">54%</p>
          Discount
        </div>
      </div>

      <button class="arrow left" @click="prev">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
          <path d="M19 12H5" stroke="currentColor" stroke-width="2" />
          <path d="M11 19l-7-7 7-7" stroke="currentColor" stroke-width="2" />
        </svg>
      </button>

      <button class="arrow right" @click="next">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
          <path d="M5 12h14" stroke="currentColor" stroke-width="2" />
          <path d="M13 5l7 7-7 7" stroke="currentColor" stroke-width="2" />
        </svg>
      </button>

      <!-- DOTS -->
      <div class="hero-dots">
        <span
          v-for="(_, i) in slides"
          :key="i"
          :class="['dot', { active: current === i }]"
          @click="current = i"
        ></span>
      </div>
    </div>
  </section>
</template>

<script>
import heroImage from '@/assets/images/hero.png'

export default {
  name: 'HeroSection',
  data() {
    return {
      current: 0,
      slides: [{ image: heroImage }, { image: heroImage }],
    }
  },
  methods: {
    next() {
      this.current = (this.current + 1) % this.slides.length
    },
    prev() {
      this.current = (this.current - 1 + this.slides.length) % this.slides.length
    },
  },
}
</script>

<style scoped>
/* ===== HERO WRAPPER ===== */
.hero {
  width: 100%;
  background: #f0f2f3;
  padding-bottom: 5rem;
}

.hero-container {
  max-width: 1640px;
  height: 500px;
  position: relative;
  display: flex;
  align-items: center;
  padding: 0px 80px;
}

/* ===== LEFT TEXT ===== */
.hero-text {
  width: 50%;
}

.hero-subtitle {
  font-size: 14px;
  color: #6b7280;
  letter-spacing: 0.05em;
  margin-left: 40px;
}

.hero-title {
  font-size: 46px;
  font-weight: 700;
  color: #272343;
  line-height: 1.2;
  margin: 10px 0 30px;
  margin-left: 40px;
  max-width: 420px;
}

.hero-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: #029fae;
  color: #fff;
  padding: 14px 26px;
  border-radius: 5px;
  border: none;
  font-size: 16px;
  cursor: pointer;
  margin-left: 40px;
}

/* ===== RIGHT IMAGE ===== */
.hero-image-wrapper {
  width: 50%;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.hero-bg-circle {
  width: 500px;
  height: 500px;
  background: #e5e7eb;
  border-radius: 50%;
  position: absolute;

  top: -160px; /* 👈 hides ~30% */
  right: 60px;

  z-index: 0; /* 👈 behind content */
}

.hero-image {
  width: 320px;
  position: relative;
  z-index: 2;
}

/* ===== DISCOUNT BADGE ===== */
.discount-badge {
  position: absolute;
  top: 5px;
  height: 100px;
  width: 100px;
  right: 90px;
  background: #ffffff;
  color: rgb(36, 32, 32);
  padding: 30px 25px;
  border-radius: 50%;
  font-size: 14px;
  font-weight: 600;
  z-index: 3;
}

.discount-badge .percentage {
  color: #f05c52;
  font-size: 20px;
  font-weight: 700;
}

/* ===== ARROWS ===== */
.arrow {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-size: 22px;
  cursor: pointer;

  display: flex;
  align-items: center;
  justify-content: center;

  color: #007580; /* arrow color */
  transition: all 0.3s ease;
}

.arrow svg {
  transition: stroke 0.3s ease;
}

/* Hover effect */
.arrow:hover {
  background: #029fae;
  border-color: #029fae;
  color: #ffffff;
}

.arrow.left {
  left: 20px;
}

.arrow.right {
  right: 20px;
}

/* ===== DOTS ===== */
.hero-dots {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
}

.dot {
  width: 10px;
  height: 10px;
  background: #d1d5db;
  border-radius: 50%;
  cursor: pointer;
}

.dot.active {
  background: #272343;
}

/* IMAGE SLIDER */
.hero-image-viewport {
  width: 320px;
  overflow: hidden;
  position: relative;
  z-index: 2;
}

.hero-image-track {
  display: flex;
  transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
}

/* .hero-image {
  flex: 0 0 100%;
  width: 320px;
} */
</style>
