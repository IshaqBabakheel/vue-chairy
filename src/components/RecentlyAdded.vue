<template>
  <section class="recently-added">
    <div class="recentlyAdded-container">
      <!-- HEADER -->
      <div class="recentlyAdded-header">
        <h2>Recently Added</h2>

        <div class="recentlyAdded-arrows">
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
        <div class="slider-track" :style="{ transform: `translateX(-${current * slideStep}px)` }">
          <!-- <div class="slide" v-for="(group, i) in productGroups" :key="i"> -->
          <div class="products-row">
            <div v-for="product in products" :key="product.id" class="product-card">
              <!-- IMAGE -->
              <div class="product-image">
                <img :src="product.image" :alt="product.name" />

                <!-- LABEL -->
                <span v-if="product.label" class="product-label" :class="product.label">
                  {{ product.label }}
                </span>

                <!-- HEART -->
                <button class="wishlist-btn">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M20.8 4.6c-1.6-1.6-4.2-1.6-5.8 0L12 7.6l-3-3c-1.6-1.6-4.2-1.6-5.8 0s-1.6 4.2 0 5.8l8.8 8.8 8.8-8.8c1.6-1.6 1.6-4.2 0-5.8z"
                    />
                  </svg>
                </button>
              </div>

              <!-- FOOTER -->
              <div class="product-footer">
                <div class="product-info">
                  <h4>{{ product.name }}</h4>
                  <p>${{ product.price }}</p>
                </div>

                <button class="cart-btn">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <!-- Cart handle -->
                    <path d="M3 3h2l2.5 12.5a2 2 0 0 0 2 1.5h7.5a2 2 0 0 0 2-1.5L21 7H6" />

                    <!-- Cart wheels -->
                    <circle cx="9" cy="20" r="1.5" />
                    <circle cx="18" cy="20" r="1.5" />
                  </svg>
                </button>
              </div>
            </div>
          </div>
          <!-- </div> -->
        </div>
      </div>
    </div>
    <hr />
  </section>
</template>

<script>
export default {
  name: 'RecentlyAdded',
  data() {
    return {
      current: 0,
      cardWidth: 230,
      gap: 30,
      products: [
        {
          id: 1,
          name: 'Library Stool Chair',
          price: 20,
          image: new URL('../assets/images/product-1.png', import.meta.url).href,
          label: 'new',
        },
        {
          id: 2,
          name: 'Modern Chair',
          price: 30,
          image: new URL('../assets/images/product-2.png', import.meta.url).href,
          label: 'sale',
        },
        {
          id: 3,
          name: 'Classic Chair',
          price: 25,
          image: new URL('../assets/images/product-3.png', import.meta.url).href,
        },
        {
          id: 4,
          name: 'Wooden Chair',
          price: 18,
          image: new URL('../assets/images/product-4.png', import.meta.url).href,
        },
        {
          id: 5,
          name: 'Wooden Chair',
          price: 18,
          image: new URL('../assets/images/product-5.png', import.meta.url).href,
        },
        {
          id: 6,
          name: 'Wooden Chair',
          price: 18,
          image: new URL('../assets/images/product-6.png', import.meta.url).href,
        },
        {
          id: 7,
          name: 'Wooden Chair',
          price: 18,
          image: new URL('../assets/images/product-7.png', import.meta.url).href,
        },
        {
          id: 8,
          name: 'Wooden Chair',
          price: 18,
          image: new URL('../assets/images/product-8.png', import.meta.url).href,
        },
      ],
    }
  },

  computed: {
    slideStep() {
      return this.cardWidth + this.gap
    },

    maxIndex() {
      return this.products.length - 4 // 4 visible cards
    },
  },

  methods: {
    next() {
      if (this.current < this.maxIndex) {
        this.current++
      }
    },
    prev() {
      if (this.current > 0) {
        this.current--
      }
    },
  },
}
</script>

<style scoped>
/* ===== SECTION ===== */

.recentlyAdded-container {
  width: 1050px;
  margin: 0 auto;
  padding-top: 4rem;
  padding-bottom: 6rem;
}

/* ===== HEADER ===== */
.recentlyAdded-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 40px;
}

.recentlyAdded-header h2 {
  padding-left: 25px;
  font-size: 32px;
  font-weight: 700;
  color: #272343;
}

.recentlyAdded-arrows {
  display: flex;
  gap: 12px;
  padding-right: 10px;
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

.products-row {
  display: flex;
  gap: 30px;
  padding-left: 30px;
}

.product-card {
  flex: 0 0 230px;
}

/* ===== PRODUCT CARD ===== */

.product-image {
  position: relative;
}

.product-image img {
  width: 230px;
  height: 200px;
  border-radius: 5px;
}

/* LABEL */
.product-label {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 4px 10px;
  font-size: 12px;
  font-weight: 600;
  border-radius: 5px;
  color: #fff;
}

.product-label.new {
  background: #01ad5a;
}

.product-label.sale {
  background: #f97316;
}

/* HEART */
.wishlist-btn {
  position: absolute;
  top: 12px;
  right: 12px;

  width: 36px;
  height: 36px;
  border-radius: 5px;
  border: none;
  background: #fff;
  cursor: pointer;
  padding-top: 5px;

  opacity: 0;
  transition: opacity 0.3s ease;
}

.product-card:hover .wishlist-btn {
  opacity: 1;
}

.product-card:hover h4 {
  color: #029fae;
}

/* ===== FOOTER ===== */
.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 16px;
}

.product-info h4 {
  font-size: 16px;
  font-weight: 400;
  margin: 0;
  color: #272343;
}

.product-info p {
  font-size: 18px;
  color: #272343;
  margin-top: 4px;
  font-weight: 600;
}

/* CART BUTTON */
.cart-btn {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  border: none;
  background: #f1f5f9;
  cursor: pointer;
  transition: background 0.3s ease;
}

.product-card:hover .cart-btn {
  background: #007580;
  color: #fff;
}

.slider-viewport {
  overflow: hidden;
  width: 100%;
}

.slider-track {
  display: flex;
  gap: 30px;
  transition: transform 0.6s ease;
}

.slide {
  min-width: 100%;
}

.slide .products-row {
  justify-content: center;
}
</style>
