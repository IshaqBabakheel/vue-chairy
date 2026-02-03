<template>
  <header class="site-header">
    <!-- TOP BAR -->
    <div class="topbar">
      <div class="container topbar-inner">
        <div class="shipping-info">
          <img src="../assets/icons/Vector.png" alt="" />
          <span><p>Free Shipping On All Orders Over $50</p></span>
        </div>

        <div class="topbar-right">
          <select>
            <option>Eng</option>
          </select>
          <a href="#">Faqs</a>
          <a href="#" class="help-link">
            <svg
              width="14"
              height="14"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <!-- outer circle -->
              <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="2" />

              <!-- vertical line (top) -->
              <line x1="12" y1="8" x2="12" y2="13" stroke="currentColor" stroke-width="2" />

              <!-- dot (bottom) -->
              <circle cx="12" cy="17" r="1.5" fill="currentColor" />
            </svg>

            Need Help
          </a>
        </div>
      </div>
    </div>

    <!-- MIDDLE BAR -->
    <div class="middle-bar">
      <div class="container middle-inner">
        <!-- Logo -->
        <div class="logo">
          <img src="../assets/icons/Logo Icon.png" alt="Comforty" />
          <span>Comforty</span>
        </div>

        <!-- Search -->
        <div class="search">
          <input type="text" placeholder="Search here..." />
          <button><img src="../assets/icons/search 1.png" alt="" /></button>
        </div>

        <!-- Icons -->
        <div class="actions">
          <a href="#" class="cart">
            <img src="../assets/icons/Cart.png" alt="" /> Cart <span class="count">2</span>
          </a>
          <a href="#" class="cart"><img src="../assets/icons/Heart.png" alt="" /></a>
          <a href="#" class="cart"><img src="../assets/icons/Profile.png" alt="" /></a>
        </div>
      </div>
    </div>

    <!-- NAV BAR -->
    <nav class="nav-bar">
      <div class="container nav-inner">
        <div class="nav-left">
          <button class="categories">
            <img src="../assets/icons/Menu.png" alt="" />
            <p>All Categories</p>
          </button>

          <ul class="links">
            <li><a class="active" href="#">Home</a></li>
            <li><a href="#">Shop</a></li>
            <li><a href="#">Product</a></li>
            <li><a href="#">Pages</a></li>
            <li><a href="#">About</a></li>
          </ul>
        </div>

        <div class="contact">Contact: <strong>(808) 555-0111</strong></div>
      </div>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'Header',
}
</script>

<style scoped>
/* GLOBAL */
.site-header {
  font-family: Inter, sans-serif;
  position: relative;
  z-index: 10;
}

.container {
  max-width: 1320px;
  margin: 0 auto;
  padding: 0 7.5rem 0 7.5rem;
}

/* TOP BAR */
.topbar {
  background: #272343;
  color: #fff;
  font-size: 14px;
}

.topbar-inner {
  height: 45px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.shipping-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.shipping-info img {
  margin-top: 4px;
}

.check {
  background: rgba(255, 255, 255, 0.15);
  padding: 2px 6px;
  border-radius: 3px;
}

.topbar-right {
  display: flex;
  gap: 24px;
  align-items: center;
}

.topbar-right a {
  text-decoration: none;
}

.help-link {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #fff;
  text-decoration: none;
  font-size: 14px;
}

.help-link:hover {
  opacity: 0.85;
}

.info-icon {
  display: block;
}

.topbar-right a,
.topbar-right span,
.topbar-right select {
  color: #fff;
  background: none;
  border: none;
  font-size: 14px;
}

/* MIDDLE BAR */
.middle-bar {
  border-bottom: 1px solid #eee;
}

.middle-inner {
  height: 84px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #f0f2f3;
}

.logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 24px;
  font-weight: 700;
  color: #272343;
}

.search {
  flex: 1;
  max-width: 420px;
  height: 44px;
  display: flex;
  background: #ffffff;
  border-radius: 8px;
  margin: 0 40px;
  box-shadow: #555;
}

.search input {
  flex: 1;
  border: none;
  background: transparent;
  padding: 0 16px;
}

.search button {
  background: none;
  border: none;
  padding: 0 16px;
  cursor: pointer;
}

.actions {
  display: flex;
  gap: 12px;
}

.actions a {
  text-decoration: none;
}

.cart {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px;
  border: none;
  height: 44px;
  display: flex;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: #555;
  color: #272343;
}

.count {
  background: #029fae;
  color: #fff;
  font-size: 12px;
  padding: 2px 6px;
  border-radius: 50%;
}

/* NAV BAR */
.nav-bar {
  border-bottom: 1px solid #eee;
}

.nav-inner {
  height: 75px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #ffffff;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 24px;
}

.categories {
  display: flex;
  align-items: center;
  height: 47px;
  padding: 0 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: #fff;
}

.categories img {
  margin-right: 10px;
}

.links {
  display: flex;
  gap: 25px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.links a {
  text-decoration: none;
  color: #272343;
}

.links .active {
  color: #029fae;
}

.links a:hover {
  color: #029fae;
}

.contact {
  font-size: 14px;
  color: #555;
}
</style>
