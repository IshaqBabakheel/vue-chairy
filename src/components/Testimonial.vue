<template>
  <section class="testimonial">
    <div class="testimonial-container">
      <!-- HEADER -->
      <div class="testimonial-header">
        <h2>What Client Says About us</h2>

        <div class="testimonial-arrows">
          <button class="arrow" @click="prev">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M19 12H5" stroke="currentColor" stroke-width="2" />
              <path d="M11 19l-7-7 7-7" stroke="currentColor" stroke-width="2" />
            </svg>
          </button>
          <button class="arrow" @click="next">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M5 12h14" stroke="currentColor" stroke-width="2" />
              <path d="M13 5l7 7-7 7" stroke="currentColor" stroke-width="2" />
            </svg>
          </button>
        </div>
      </div>

      <div class="slider-viewport">
        <div class="slider-track" :style="trackStyle">
          <div class="testimonial-card" v-for="item in testimonials" :key="item.id">
            <p class="main">“{{ item.text }}”</p>

            <div class="footer">
              <div class="profile">
                <img :src="item.image" />
                <div class="info">
                  <h2>{{ item.name }}</h2>
                  <p>{{ item.role }}</p>
                </div>
              </div>

              <div class="quotes">
                <img src="../assets/icons/double_quotes.svg" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      index: 0,
      cardWidth: 490,
      gap: 24,

      testimonials: [
        {
          id: 1,
          name: 'Kristin Watson',
          role: 'Fashion Designer',
          text: 'Nullam sapien elit, dignissim eu viverra et, scelerisque et felis. Aliquam egestas dui elit, quis tincidunt lacus aliquam et. Duis nulla velit, dignissim ut odio ac, eleifend luctus leo. Ut ac imperdiet velit. Aliquam semper ex in volutpat rutrum. ',
          image: new URL('../assets/images/profiles/profile-1.png', import.meta.url).href,
        },
        {
          id: 2,
          name: 'Esther Howard',
          role: 'Fashion Designer',
          text: 'Nullam sapien elit, dignissim eu viverra et, scelerisque et felis. Aliquam egestas dui elit, quis tincidunt lacus aliquam et. Duis nulla velit, dignissim ut odio ac, eleifend luctus leo. Ut ac imperdiet velit. Aliquam semper ex in volutpat rutrum. ',
          image: new URL('../assets/images/profiles/profile-2.png', import.meta.url).href,
        },
        {
          id: 3,
          name: 'Robert Fox',
          role: 'UI Designer',
          text: 'Nullam sapien elit, dignissim eu viverra et, scelerisque et felis. Aliquam egestas dui elit, quis tincidunt lacus aliquam et. Duis nulla velit, dignissim ut odio ac, eleifend luctus leo. Ut ac imperdiet velit. Aliquam semper ex in volutpat rutrum. ',
          image: new URL('../assets/images/profiles/profile-1.png', import.meta.url).href,
        },
        {
          id: 4,
          name: 'Jenny Wilson',
          role: 'Developer',
          text: 'Nullam sapien elit, dignissim eu viverra et, scelerisque et felis. Aliquam egestas dui elit, quis tincidunt lacus aliquam et. Duis nulla velit, dignissim ut odio ac, eleifend luctus leo. Ut ac imperdiet velit. Aliquam semper ex in volutpat rutrum. ',
          image: new URL('../assets/images/profiles/profile-2.png', import.meta.url).href,
        },
      ],
    }
  },

  computed: {
    trackStyle() {
      return {
        transform: `translateX(-${this.index * (this.cardWidth + this.gap)}px)`,
        transition: 'transform 0.6s cubic-bezier(0.22,1,0.36,1)',
      }
    },
  },

  methods: {
    next() {
      if (this.index < this.testimonials.length - 2) {
        this.index++
      }
    },
    prev() {
      if (this.index > 0) {
        this.index--
      }
    },
  },
}
</script>

<style scoped>
/* ===== SECTION ===== */
.testimonial {
  width: 1263px;
  background-color: #f0f2f3;
  height: 450px;
  padding-top: 10px;
}

.testimonial-container {
  width: 1050px;
  margin: 0 auto;
}

/* ===== HEADER ===== */
.testimonial-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 40px;
}

.testimonial-header h2 {
  font-size: 32px;
  font-weight: 700;
  color: #272343;
  margin-left: 10px;
  margin-bottom: 2rem;
}

.testimonial-arrows {
  display: flex;
  gap: 12px;
  margin-right: 40px;
}

/* arrows reuse hero style */
.arrow {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  cursor: pointer;

  display: flex;
  align-items: center;
  justify-content: center;

  color: #272343;
  transition: all 0.3s ease;
}

.arrow:hover {
  background: #029fae;
  color: #fff;
  border-color: #029fae;
}

.testimonial-row {
  display: flex;
  align-items: center;
  justify-content: space-between;

  gap: 50px;
  padding-right: 2rem;
  width: 100%;
}

.testimonial-card {
  width: 490px;
  flex-shrink: 0;

  background: #fff;
  padding: 32px;
  border-radius: 12px;

  display: flex;
  flex-direction: column;
  justify-content: space-between;

  height: 290px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}

.testimonial-card .main {
  position: relative;
  padding-left: 18px; /* space for line */
  font-size: 16px;
  line-height: 1.7;
  color: #636270;
}

.testimonial-card .main::before {
  content: '';
  position: absolute;
  left: 0;
  top: 6px;
  width: 3px;
  height: calc(100% - 12px);
  background-color: #3cb6a0; /* accent color */
  border-radius: 2px;
}

/* ===== FOOTER ===== */
.footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.profile {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-top: 0;
}

.profile img {
  width: 48px;
  height: 48px;
  border-radius: 50%;
}

.footer .info {
  margin-left: 10px;
}

.footer h2 {
  font-size: 18px;
  font-weight: 600;
  margin: 0;
  color: #272343;
}

.footer p {
  font-size: 16px;
  color: #636270;
  margin-top: 4px;
  font-weight: 400;
}

.quotes {
  align-self: flex-start;
}

.quotes img {
  width: 150px;
  height: 130px;
}

.slider-viewport {
  width: 1030px;
  overflow: hidden;
  padding: 0 12px; /* FIX border-radius cut */
}

.slider-track {
  display: flex;
  gap: 24px;
}

.slide {
  min-width: 100%;
}

.testimonial-row {
  display: flex;
  align-items: stretch; /* IMPORTANT */
  gap: 24px;
}
</style>
