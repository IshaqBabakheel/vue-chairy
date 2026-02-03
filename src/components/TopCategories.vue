<template>
  <section class="top-categories">
    <div class="categories-container">
      <!-- HEADER -->
      <div class="categories-header">
        <h2>Top Categories</h2>

        <div class="category-arrows">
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

      <!-- VIEWPORT: allow overflow so peeks are visible -->
      <div class="categories-viewport">
        <div class="categories-track" :style="trackStyle" @transitionend="onTransitionEnd">
          <div
            v-for="(cat, i) in loopedCategories"
            :key="i"
            class="category-card"
            :class="{ peek: isPeek(i), active: isActive(i) }"
          >
            <img :src="cat.image" />

            <div class="category-footer">
              <h4>{{ cat.name }}</h4>
              <p>{{ cat.count }} Products</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'TopCategories',

  data() {
    return {
      current: 1,
      cardWidth: 313,
      gap: 30,
      transitionEnabled: true,

      categories: [
        {
          name: 'Wing Chair',
          count: 35,
          image: new URL('../assets/images/category-1.png', import.meta.url).href,
        },
        {
          name: 'Wooden Chair',
          count: 20,
          image: new URL('../assets/images/category-2.png', import.meta.url).href,
        },
        {
          name: 'Desk Chair',
          count: 15,
          image: new URL('../assets/images/category-3.png', import.meta.url).href,
        },
        {
          name: 'Sofa Chair',
          count: 10,
          image: new URL('../assets/images/category-4.png', import.meta.url).href,
        },
        {
          name: 'New Chair',
          count: 100,
          image: new URL('../assets/images/category-5.png', import.meta.url).href,
        },
      ],
    }
  },

  computed: {
    slideStep() {
      return this.cardWidth + this.gap
    },

    peekOffset() {
      return Math.round(this.cardWidth * 0.3)
    },

    loopedCategories() {
      // Add clones at both ends for seamless looping
      return [
        this.categories[this.categories.length - 2], // Second last item at the beginning
        this.categories[this.categories.length - 1], // Last item at the beginning
        ...this.categories, // All original items
        this.categories[0], // First item at the end
        this.categories[1], // Second item at the end
      ]
    },

    trackStyle() {
      return {
        transform: `translateX(-${this.current * this.slideStep - this.peekOffset}px)`,
        transition: this.transitionEnabled ? 'transform 0.6s cubic-bezier(0.22,1,0.36,1)' : 'none',
      }
    },
  },

  methods: {
    next() {
      this.transitionEnabled = true
      this.current++
    },

    prev() {
      this.transitionEnabled = true
      this.current--
    },

    onTransitionEnd() {
      const totalReal = this.categories.length
      const totalLooped = this.loopedCategories.length

      // Handle seamless looping when we reach the cloned items
      if (this.current === totalReal + 1) {
        // Moved past last real item to the first clone at the end
        this.transitionEnabled = false
        this.current = 1 // Jump to first real item

        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            this.transitionEnabled = true
          })
        })
      }

      if (this.current === 0) {
        // Moved before first real item to the last clone at the beginning
        this.transitionEnabled = false
        this.current = totalReal // Jump to last real item

        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            this.transitionEnabled = true
          })
        })
      }
    },

    isActive(i) {
      // The center 3 cards are active
      return i >= this.current && i <= this.current + 2
    },

    isPeek(i) {
      // The cards just outside the active area are peeks
      return i === this.current - 1 || i === this.current + 3
    },
  },
}
</script>

<style scoped>
/* layout */
.top-categories {
  padding: 50px 0;
}

/* the centered container: EXACT width for 3 cards + gaps */
.categories-container {
  width: calc((370px * 3) + (30px * 2)); /* 3 cards + 2 gaps = container width */
  margin: 0 auto;
  margin-right: 15rem;
}

/* header */
.categories-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 2.5rem;
  margin-left: 8rem;
}
.categories-header h2 {
  font-size: 33px;
  margin: 0;
}

/* allow peeks to be visible by letting viewport overflow visible.
   The container centers the visible 3 cards; peeks extend outside container */
.categories-viewport {
  overflow: hidden; /* allow side cards to show */
  position: relative;
  width: 1263px;
  padding-left: 2.5rem;
}

/* track */
.categories-track {
  display: flex;
  gap: 30px;
  align-items: stretch;
  /* transition handled via inline style (trackStyle) */
}

/* card */
.category-card {
  width: 313px;
  height: 300px;
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  flex-shrink: 0;

  transition:
    filter 0.35s ease,
    opacity 0.35s ease,
    transform 0.35s ease;
}

/* CENTER 3 visible cards: sharp */
.category-card.active {
  filter: none;
  opacity: 1;
  transform: none;
}

/* PEEK cards (outside the main 3): blurred and dim */
.category-card.peek {
  filter: blur(3px);
  opacity: 0.55;
  transform: scale(0.98);
}

/* other non-visible (further away) slightly hidden */
.category-card:not(.active):not(.peek) {
  opacity: 0.4;
  filter: blur(4px);
  transform: scale(0.96);
}

/* image + footer */
.category-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.category-footer {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 20%;
  background: rgba(0, 0, 0, 0.55);
  color: #fff;
  padding: 12px;
}

/* arrows */
.category-arrows {
  display: flex;
  gap: 12px;
  margin-right: 2rem;
}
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
  transition: all 0.25s ease;
}
.arrow:hover {
  background: #029fae;
  color: #fff;
  border-color: #029fae;
}
</style>
