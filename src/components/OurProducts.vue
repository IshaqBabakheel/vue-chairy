<template>
  <section class="our-products">
    <div class="our-container">
      <!-- HEADER -->
      <div class="our-header">
        <h2>Our Products</h2>

        <ul class="filter-menu">
          <li><a href="" class="active">ALL</a></li>
          <li><a href="">NEWEST</a></li>
          <li><a href="">TRENDING</a></li>
          <li><a href="">BEST SELLERS</a></li>
          <li><a href="">FEATURED</a></li>
        </ul>
      </div>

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
    </div>
  </section>
</template>

<script>
export default {
  name: 'OurProducts',
  data() {
    return {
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
}
</script>

<style scoped>
/* ===== SECTION ===== */

.our-container {
  width: 1000px;
  margin: 0 auto;
  margin-bottom: 50px;
}

/* ===== HEADER ===== */
.our-header {
  margin-bottom: 40px;
}
.our-header h2 {
  text-align: center;
}

.filter-menu a {
  position: relative;
  padding-bottom: 6px;
  transition: color 0.3s ease;
  text-decoration: none;
  color: #9a9caa;
  font-size: medium;
}

/* underline */
.filter-menu a::after {
  content: '';
  position: absolute;
  left: 50%;
  bottom: 0;
  width: 0;
  height: 2px;
  background-color: #029fae;
  transition: all 0.25s ease;
  transform: translateX(-50%);
  border-radius: 2px;
}

/* hover */
.filter-menu a:hover {
  color: #272343;
}

.filter-menu a:hover::after {
  width: 100%;
}

/* active */
.filter-menu a.active {
  color: #272343;
}

.filter-menu a.active::after {
  width: 100%;
}

.our-header ul {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-right: 16rem;
  margin-left: 16rem;
  list-style: none;
  margin-top: 1.3rem;
  margin-bottom: 4rem;
}

.our-header h2 {
  font-size: 32px;
  font-weight: 700;
  color: #272343;
}

.our-arrows {
  display: flex;
  gap: 12px;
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
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}

.product-card {
  width: 100%;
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
  transition: transform 0.6s ease-in-out;
}

.slide {
  min-width: 100%;
}

.slide .products-row {
  justify-content: center;
}
</style>
