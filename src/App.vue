<template>
  <div id="app">
    <!-- Navbar -->
    <nav class="navbar">
      <div class="container">
        <router-link to="/" class="logo">Technova</router-link>

        <ul class="nav-links">
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/products">Shop</router-link></li>
          <li><router-link to="/products?category=on-sale">Deals</router-link></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Contact</a></li>
        </ul>

        <div class="nav-icons">
          <router-link to="/products" aria-label="Search">
            <i class="fas fa-search"></i>
          </router-link>
          <router-link to="/wishlist" aria-label="Wishlist">
            <i class="far fa-heart"></i>
          </router-link>
          <router-link to="/cart" aria-label="Cart" class="cart-link">
            <i class="fas fa-shopping-bag"></i>
            <span v-if="cartCount > 0" class="cart-badge">{{ cartCount }}</span>
          </router-link>
          <router-link v-if="!isLoggedIn" to="/login" aria-label="Login">
            <i class="far fa-user"></i>
          </router-link>
          <div v-else class="user-menu" @click="toggleUserMenu">
            <i class="fas fa-user-circle"></i>
            <div v-if="showUserMenu" class="user-dropdown">
              <router-link to="/profile">Profile</router-link>
              <router-link to="/orders">Orders</router-link>
              <a href="#" @click.prevent="handleLogout">Logout</a>
            </div>
          </div>
        </div>
      </div>
    </nav>

    <!-- Main Content -->
    <main>
      <router-view />
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-grid">
          <div>
            <h4>Technova</h4>
            <p>The hottest tech. The coolest offers.</p>
            <p style="margin-top:8px; color:#555;">
              <i class="fas fa-map-marker-alt"></i> 123 Tech Street, SV<br />
              <i class="fas fa-phone"></i> +1 (800) 555-TECH<br />
              <i class="fas fa-envelope"></i> hello@technova.com
            </p>
          </div>
          <div>
            <h4>Shop</h4>
            <a href="#">Laptops</a>
            <a href="#">Smartphones</a>
            <a href="#">Headphones</a>
            <a href="#">Accessories</a>
            <a href="#">Gaming</a>
          </div>
          <div>
            <h4>Support</h4>
            <a href="#">Help Center</a>
            <a href="#">Returns</a>
            <a href="#">Shipping</a>
            <a href="#">Warranty</a>
            <a href="#">Contact</a>
          </div>
          <div>
            <h4>Company</h4>
            <a href="#">About Us</a>
            <a href="#">Careers</a>
            <a href="#">Blog</a>
            <a href="#">Press</a>
            <a href="#">Partners</a>
          </div>
        </div>
        <div class="footer-bottom">
          <span>© 2026 Technova. All rights reserved.</span>
          <span>
            <a href="#" style="display:inline; margin-left:16px;">Privacy Policy</a>
            <a href="#" style="display:inline; margin-left:16px;">Terms of Service</a>
          </span>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import api from './axios';

const router = useRouter();
const showUserMenu = ref(false);
const cartCount = ref(0);

const isLoggedIn = computed(() => !!localStorage.getItem('token'));

const toggleUserMenu = () => {
  showUserMenu.value = !showUserMenu.value;
};

const handleLogout = () => {
  localStorage.removeItem('token');
  localStorage.removeItem('user');
  delete api.defaults.headers.common['Authorization'];
  router.push('/login');
  showUserMenu.value = false;
};

// Close dropdown on click outside
document.addEventListener('click', (e) => {
  const target = e.target as HTMLElement;
  if (!target.closest('.user-menu')) {
    showUserMenu.value = false;
  }
});

onMounted(() => {
  // Get cart count from localStorage or API
  const cart = JSON.parse(localStorage.getItem('cart') || '[]');
  cartCount.value = cart.length;
});
</script>

<style>
/* ===== GLOBAL STYLES ===== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #0a0a0f;
  color: #e0e0e0;
  line-height: 1.6;
}

a {
  text-decoration: none;
  color: inherit;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 24px;
}

/* ===== NAVBAR ===== */
.navbar {
  background: rgba(10, 10, 15, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  padding: 16px 0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.logo {
  font-size: 28px;
  font-weight: 800;
  background: linear-gradient(135deg, #6c5ce7, #fd79a8);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -1px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
  list-style: none;
}

.nav-links a {
  font-size: 14px;
  font-weight: 500;
  color: #aaa;
  transition: color 0.3s ease;
  position: relative;
}

.nav-links a:hover,
.nav-links a.router-link-active {
  color: #fff;
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: #6c5ce7;
  transition: width 0.3s ease;
}

.nav-links a:hover::after,
.nav-links a.router-link-active::after {
  width: 100%;
}

.nav-icons {
  display: flex;
  gap: 20px;
  align-items: center;
}

.nav-icons a {
  color: #aaa;
  font-size: 18px;
  transition: color 0.3s ease;
  position: relative;
}

.nav-icons a:hover {
  color: #fff;
}

.cart-link {
  position: relative;
}

.cart-badge {
  position: absolute;
  top: -8px;
  right: -10px;
  background: #6c5ce7;
  color: #fff;
  font-size: 10px;
  font-weight: 700;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.user-menu {
  position: relative;
  cursor: pointer;
  font-size: 22px;
  color: #aaa;
}

.user-menu:hover {
  color: #fff;
}

.user-dropdown {
  position: absolute;
  right: 0;
  top: 36px;
  background: #1a1a2e;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 8px 0;
  min-width: 140px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.6);
  z-index: 10;
}

.user-dropdown a {
  display: block;
  padding: 10px 20px;
  color: #ccc;
  font-size: 14px;
  transition: all 0.3s ease;
}

.user-dropdown a:hover {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

/* ===== FOOTER ===== */
.footer {
  background: rgba(0, 0, 0, 0.4);
  padding: 48px 0 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.03);
  margin-top: 40px;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 40px;
  margin-bottom: 32px;
}

.footer h4 {
  font-size: 16px;
  font-weight: 700;
  margin-bottom: 16px;
  color: #eee;
}

.footer p,
.footer a {
  color: #666;
  font-size: 14px;
  line-height: 2;
  display: block;
  transition: color 0.3s ease;
}

.footer a:hover {
  color: #a29bfe;
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  padding-top: 20px;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
  font-size: 14px;
  color: #444;
}

/* ===== RESPONSIVE NAV ===== */
@media (max-width: 768px) {
  .navbar .container {
    flex-direction: column;
    align-items: stretch;
  }

  .nav-links {
    justify-content: center;
    flex-wrap: wrap;
    gap: 16px;
  }

  .nav-icons {
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 16px;
  }

  .footer-grid {
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
}
</style>