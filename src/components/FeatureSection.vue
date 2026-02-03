<template>
  <section class="feature-section">
    <div class="feature-container">
      <!-- ITEM -->
      <div class="feature-item">
        <div class="feature-icon">
          <!-- discount icon -->
          <img src="../assets/icons/box.png" alt="" />
        </div>
        <div class="feature-info">
          <h4>Discount</h4>
          <p>Every week new sales</p>
        </div>
      </div>

      <div class="feature-item">
        <div class="feature-icon">
          <!-- truck icon -->
          <img src="../assets/icons/delivery-truck.png" alt="" />
        </div>
        <div class="feature-info">
          <h4>Free Delivery</h4>
          <p>100% free for all orders</p>
        </div>
      </div>

      <div class="feature-item">
        <div class="feature-icon">
          <!-- support icon -->
          <img src="../assets/icons/24-hours.png" alt="" />
        </div>
        <div class="feature-info">
          <h4>Great Support 24/7</h4>
          <p>We care about your experience</p>
        </div>
      </div>

      <div class="feature-item">
        <div class="feature-icon">
          <!-- lock icon -->
          <img src="../assets/icons/shield.png" alt="" />
        </div>
        <div class="feature-info">
          <h4>Secure Payment</h4>
          <p>100% secure payment methods</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'FeatureSection',
}
</script>

<style scoped>
/* ===== FEATURE SECTION ===== */
.feature-section {
  position: relative;
  z-index: 5; /* 👈 above hero */
  margin-top: -75px; /* 👈 half overlap hero */
}

/* white floating box */
.feature-container {
  width: 1000px;
  height: 130px;
  margin: 0 auto;
  border-radius: 10px;
  background: #ffffff;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);

  display: flex;
  align-items: center;
  justify-content: space-evenly;
}

/* each item */
.feature-item {
  display: flex;
  align-items: center;
  gap: 16px;
}

/* icon */
.feature-icon {
  width: 48px;
  height: 48px;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 50%;
}

/* text */
.feature-info h4 {
  font-size: 14px;
  font-weight: 550;
  color: #272343;
  margin: 0;
}

.feature-info p {
  font-size: 12px;
  color: #6b7280;
  margin: 4px 0 0;
}
</style>
