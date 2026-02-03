<template>
  <footer class="footer">
    <div class="footer-container">
      <!-- Column 1 -->
      <div class="footer-brand">
        <div class="logo">
          <img src="../assets/icons/Logo Icon.png" alt="logo" />
          <h3>Comforty</h3>
        </div>

        <p>
          Vivamus tristique odio sit amet velit semper, eu posuere turpis interdum. Cras egestas
          purus
        </p>

        <div class="socials">
          <a href="#"><img src="../assets/social-icons/facebook.svg" alt="" /></a>
          <a href="#"><img src="../assets/social-icons/twitter.svg" alt="" /></a>
          <a href="#"><img src="../assets/social-icons/instagram.svg" alt="" /></a>
          <a href="#"><img src="../assets/social-icons/pinterest.svg" alt="" /></a>
          <a href="#"><img src="../assets/social-icons/youtube.svg" alt="" /></a>
        </div>
      </div>

      <!-- Column 2 -->
      <div class="footer-links">
        <h4>CATEGORY</h4>
        <ul>
          <li><a href="">Sofa</a></li>
          <li><a href="">Armchair</a></li>
          <li><a href="">Wing Chair</a></li>
          <li><a class="active" href="">Desk Chair</a></li>
          <li><a href="">Wooden Chair</a></li>
          <li><a href="">Park Bench</a></li>
        </ul>
      </div>

      <!-- Column 3 -->
      <div class="footer-links">
        <h4>SUPPORT</h4>
        <ul>
          <li><a href="">Help & Support</a></li>
          <li><a href="">Terms & Conditions</a></li>
          <li><a href="">Privacy Policy</a></li>
          <li><a href="">Help</a></li>
        </ul>
      </div>

      <!-- Column 4 -->
      <div class="footer-newsletter">
        <h4>NEWSLETTER</h4>

        <div class="newsletter-form">
          <input type="email" placeholder="Your email" />
          <button>Subscribe</button>
        </div>

        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam tincidunt erat enim.</p>
      </div>
    </div>

    <hr />
    <!-- Bottom -->
    <div class="footer-bottom">
      <p>© 2021 - Blogy - Designed & Develop by <strong>Zakirsoft</strong></p>

      <div class="payments">
        <img src="../assets/footer-logos/logo-1.svg" />
        <img src="../assets/footer-logos/logo-2.svg" />
        <img src="../assets/footer-logos/logo-3.svg" />
        <img src="../assets/footer-logos/logo-4.svg" />
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
}
</script>

<style scoped>
.footer {
  background: #ffffff;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 2fr;
  gap: 60px;
  padding: 90px 90px 30px 90px;
}

/* Brand */
.footer-brand .logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.footer-brand h3 {
  font-size: 22px;
  font-weight: 700;
  color: #272343;
}

.footer-brand p {
  margin: 20px 0;
  color: #6b7280;
  line-height: 1.6;
  font-size: 15px;
}

.socials {
  display: flex;
  gap: 12px;
}

.socials a {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #272343;
  transition: 0.3s;
}

.socials a:hover {
  color: #fff;
  border: 1px solid #029fae;
}

/* Links */
.footer-links h4,
.footer-newsletter h4 {
  font-size: 14px;
  letter-spacing: 0.08em;
  color: #9ca3af;
  margin-bottom: 20px;
}

.footer-links ul {
  list-style: none;
  padding: 0;
}

.footer-links li {
  margin-bottom: 12px;
  font-size: 15px;
}

.footer-links a {
  position: relative;
  text-decoration: none;
  color: #272343;
  padding-bottom: 6px; /* spacing for underline */
  transition: color 0.3s ease;
}

/* underline */
.footer-links a::after {
  content: '';
  position: absolute;
  left: 50%;
  bottom: 0;
  width: 0;
  height: 2px;
  background-color: #029fae;
  border-radius: 2px;
  transform: translateX(-50%);
  /* transition: width 0.3s ease; */
}

/* hover effect */
.footer-links a:hover {
  color: #029fae;
}

.footer-links a:hover::after {
  width: 100%;
}

/* active link */
.footer-links a.active {
  color: #029fae;
}

.footer-links a.active::after {
  width: 100%;
}

/* Newsletter */
.newsletter-form {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.newsletter-form input {
  flex: 1;
  height: 44px;
  padding: 0 14px;
  border-radius: 6px;
  border: 1px solid #e5e7eb;
}

.newsletter-form button {
  background: #029fae;
  color: #fff;
  border: none;
  padding: 0 22px;
  border-radius: 6px;
  cursor: pointer;
}

.footer-newsletter p {
  font-size: 14px;
  color: #6b7280;
  line-height: 1.6;
}

/* Bottom */
.footer-bottom {
  padding: 20px 90px;
  max-width: 1200px;
  margin: 0 auto;

  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-bottom p {
  font-size: 14px;
  color: #9ca3af;
}

.footer-bottom strong {
  color: #272343;
}

.payments {
  display: flex;
  gap: 14px;
  align-items: center;
}

hr {
  border: none;
  height: 1px;
  background-color: #e5e7eb;
}
</style>
