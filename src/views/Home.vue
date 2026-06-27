<template>
  <div class="home">
    <!-- Hero Banner -->
    <section class="hero">
      <div class="container">
        <div class="hero-grid">
          <div class="hero-content">
            <span class="hero-badge">🔥 SUMMER SALE</span>
            <h1>
              Get the Best Tech<br />
              <span class="gradient-text">Up to 20% Off</span>
            </h1>
            <p class="hero-description">
              Discover amazing gadgets with best deals and free shipping on all orders.
            </p>
            <div class="hero-actions">
              <router-link to="/products" class="btn-primary">
                <i class="fas fa-shopping-bag"></i> Shop Now
              </router-link>
              <router-link to="/products" class="btn-secondary">
                Explore Deals
              </router-link>
            </div>
            <div class="hero-stats">
              <div class="stat-item">
                <span class="stat-number">50K+</span>
                <span class="stat-label">Happy Customers</span>
              </div>
              <div class="stat-item">
                <span class="stat-number">10K+</span>
                <span class="stat-label">Products Sold</span>
              </div>
              <div class="stat-item">
                <span class="stat-number">4.9★</span>
                <span class="stat-label">Average Rating</span>
              </div>
            </div>
          </div>
          <div class="hero-image">
            <div class="hero-illustration">
              <i class="fas fa-laptop-code"></i>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section class="features">
      <div class="container">
        <div class="features-grid">
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-truck"></i>
            </div>
            <h4>Free Shipping</h4>
            <p>On orders over $50</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-undo-alt"></i>
            </div>
            <h4>30 Days Return</h4>
            <p>Money back guarantee</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-lock"></i>
            </div>
            <h4>Secure Payment</h4>
            <p>100% secure payment</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-headset"></i>
            </div>
            <h4>24/7 Support</h4>
            <p>Dedicated support</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Categories -->
    <section class="categories">
      <div class="container">
        <div class="section-header">
          <div>
            <h2>Shop by Categories</h2>
            <p class="section-subtitle">Find what you're looking for</p>
          </div>
          <router-link to="/products" class="view-all">View All →</router-link>
        </div>
        <div class="categories-grid">
          <div
            v-for="category in categories"
            :key="category.name"
            class="category-card"
            @click="navigateToCategory(category.name)"
          >
            <div class="category-icon" :style="{ background: category.color }">
              <i :class="category.icon"></i>
            </div>
            <span class="category-name">{{ category.name }}</span>
            <span class="category-count">{{ category.count }} products</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Products -->
    <section class="products-section">
      <div class="container">
        <div class="section-header">
          <div>
            <h2>Featured Products</h2>
            <p class="section-subtitle">Curated just for you</p>
          </div>
          <router-link to="/products" class="view-all">View All →</router-link>
        </div>
        <div class="product-grid">
          <ProductCard
            v-for="product in featuredProducts"
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </section>

    <!-- Category Banners -->
    <section class="category-banners">
      <div class="container">
        <div class="banners-grid">
          <div class="banner-card smartphones">
            <div class="banner-content">
              <span class="banner-tag">📱 Smartphones</span>
              <h3>Big Saving on Smartphones</h3>
              <p>Up to 30% off on latest models</p>
              <router-link to="/products?category=smartphones" class="btn-primary btn-small">
                Shop Now →
              </router-link>
            </div>
            <i class="fas fa-mobile-alt banner-icon"></i>
          </div>
          <div class="banner-card accessories">
            <div class="banner-content">
              <span class="banner-tag">🎧 Accessories</span>
              <h3>Best Accessories For You</h3>
              <p>Complete your setup with premium gear</p>
              <router-link to="/products?category=accessories" class="btn-primary btn-small">
                Shop Now →
              </router-link>
            </div>
            <i class="fas fa-headphones banner-icon"></i>
          </div>
        </div>
      </div>
    </section>

    <!-- New Arrivals -->
    <section class="products-section">
      <div class="container">
        <div class="section-header">
          <div>
            <h2>New Arrivals</h2>
            <p class="section-subtitle">Fresh products just landed</p>
          </div>
          <router-link to="/products" class="view-all">View All →</router-link>
        </div>
        <div class="product-grid">
          <ProductCard
            v-for="product in newArrivals"
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
      <div class="container">
        <div class="newsletter-content">
          <div class="newsletter-text">
            <div class="newsletter-icon-wrapper">
              <i class="fas fa-envelope"></i>
            </div>
            <div>
              <h3>Subscribe to our newsletter</h3>
              <p>Get the latest updates on new products and upcoming sales</p>
            </div>
          </div>
          <form class="newsletter-form" @submit.prevent="subscribeNewsletter">
            <input
              type="email"
              v-model="newsletterEmail"
              placeholder="Enter your email"
              required
            />
            <button type="submit" class="btn-primary">
              <i class="fas fa-paper-plane"></i> Subscribe
            </button>
          </form>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import ProductCard from '@/components/product/ProductCard.vue';
import api from '@/axios';

const router = useRouter();
const newsletterEmail = ref('');

const featuredProducts = ref([]);
const newArrivals = ref([]);

const categories = [
  { name: 'Laptops', icon: 'fas fa-laptop', color: '#6c5ce7', count: 24 },
  { name: 'Smartphones', icon: 'fas fa-mobile-alt', color: '#00b894', count: 18 },
  { name: 'Headphones', icon: 'fas fa-headphones', color: '#fdcb6e', count: 12 },
  { name: 'Smartwatches', icon: 'fas fa-clock', color: '#e17055', count: 8 },
  { name: 'Cameras', icon: 'fas fa-camera', color: '#0984e3', count: 15 },
  { name: 'Accessories', icon: 'fas fa-plug', color: '#00cec9', count: 20 },
  { name: 'Gaming', icon: 'fas fa-gamepad', color: '#fd79a8', count: 10 },
  { name: 'Speakers', icon: 'fas fa-volume-up', color: '#a29bfe', count: 6 },
];

const fetchProducts = async () => {
  try {
    const response = await api.get('/products/home');
    featuredProducts.value = response.data.featured || [];
    newArrivals.value = response.data.new_arrivals || [];
  } catch (error) {
    // Fallback data WITH REAL IMAGES
    featuredProducts.value = [
      { 
        id: 1, 
        name: 'MacBook Air M2', 
        price: 949, 
        old_price: 1099, 
        rating: 4.5, 
        reviews: 128, 
        image: 'https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 2, 
        name: 'iPhone 15 Pro', 
        price: 1079, 
        old_price: 1199, 
        rating: 4.8, 
        reviews: 89, 
        image: 'https://images.unsplash.com/photo-1695048133142-1a20484d2569?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 3, 
        name: 'Sony WH-1000XM5', 
        price: 279, 
        old_price: 349, 
        rating: 4.7, 
        reviews: 76, 
        image: 'https://images.unsplash.com/photo-1618366712010-f4ae9c647dcb?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 4, 
        name: 'Apple Watch Series 9', 
        price: 399, 
        old_price: 499, 
        rating: 4.6, 
        reviews: 64, 
        image: 'https://images.unsplash.com/photo-1546868871-7041f2a55e12?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 5, 
        name: 'AirPods Pro 2', 
        price: 249, 
        old_price: 299, 
        rating: 4.9, 
        reviews: 95, 
        image: 'https://images.unsplash.com/photo-1600294037681-c80b4cb5b434?w=400&h=400&fit=crop&crop=center'
      },
    ];
    newArrivals.value = [
      { 
        id: 6, 
        name: 'DJI Mini 3 Drone', 
        price: 469, 
        rating: 4.5, 
        reviews: 23, 
        image: 'https://images.unsplash.com/photo-1507582020474-9a35b7d455d9?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 7, 
        name: 'Canon EOS R50 Camera', 
        price: 599, 
        rating: 4.4, 
        reviews: 52, 
        image: 'https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 8, 
        name: 'JBL Flip 6 Speaker', 
        price: 129, 
        rating: 4.3, 
        reviews: 32, 
        image: 'https://images.unsplash.com/photo-1608043152269-423dbba4e7e1?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 9, 
        name: 'ASUS ROG Zephyrus G14', 
        price: 1299, 
        rating: 4.7, 
        reviews: 28, 
        image: 'https://images.unsplash.com/photo-1593642702821-c8da6771f0c6?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 10, 
        name: 'iPad Air 5th Gen', 
        price: 599, 
        rating: 4.6, 
        reviews: 45, 
        image: 'https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=400&h=400&fit=crop&crop=center'
      },
      { 
        id: 11, 
        name: 'Samsung 27" Monitor', 
        price: 279, 
        rating: 4.2, 
        reviews: 18, 
        image: 'https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?w=400&h=400&fit=crop&crop=center'
      },
    ];
  }
};

const navigateToCategory = (category: string) => {
  router.push({ path: '/products', query: { category: category.toLowerCase() } });
};

const subscribeNewsletter = async () => {
  try {
    await api.post('/newsletter/subscribe', { email: newsletterEmail.value });
    alert('🎉 Subscribed successfully!');
    newsletterEmail.value = '';
  } catch (error) {
    alert('Subscription failed. Please try again.');
  }
};

onMounted(() => {
  fetchProducts();
});
</script>

<style scoped>
/* ============================================
   GLOBAL
   ============================================ */
.home {
  background: #0a0a0f;
  color: #e0e0e0;
  overflow-x: hidden;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 24px;
}

/* ============================================
   HERO SECTION
   ============================================ */
.hero {
  padding: 80px 0 60px;
  background: radial-gradient(ellipse at 30% 50%, rgba(108, 92, 231, 0.08), transparent 70%),
              linear-gradient(180deg, #0a0a0f 0%, #0f0f1a 100%);
  border-bottom: 1px solid rgba(255, 255, 255, 0.03);
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(108, 92, 231, 0.05), transparent 70%);
  border-radius: 50%;
  pointer-events: none;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.hero-badge {
  display: inline-block;
  background: linear-gradient(135deg, rgba(231, 76, 60, 0.2), rgba(231, 76, 60, 0.05));
  color: #e74c3c;
  padding: 6px 20px;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.5px;
  border: 1px solid rgba(231, 76, 60, 0.2);
  backdrop-filter: blur(10px);
  width: fit-content;
}

.hero-content h1 {
  font-size: 56px;
  font-weight: 800;
  line-height: 1.08;
  background: linear-gradient(180deg, #ffffff 0%, #e0e0e0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.gradient-text {
  background: linear-gradient(135deg, #6c5ce7, #fd79a8, #6c5ce7);
  background-size: 200% 200%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: gradientShift 3s ease-in-out infinite;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.hero-description {
  font-size: 18px;
  color: #888;
  max-width: 480px;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.hero-stats {
  display: flex;
  gap: 48px;
  margin-top: 8px;
  padding-top: 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.stat-item {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 24px;
  font-weight: 700;
  color: #fff;
}

.stat-label {
  font-size: 14px;
  color: #666;
}

.hero-illustration {
  width: 100%;
  max-width: 450px;
  aspect-ratio: 1;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  border-radius: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 100px;
  color: #6c5ce7;
  margin: 0 auto;
  border: 1px solid rgba(108, 92, 231, 0.15);
  box-shadow: 0 20px 60px rgba(108, 92, 231, 0.1);
  position: relative;
  overflow: hidden;
}

.hero-illustration::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(from 0deg, transparent, rgba(108, 92, 231, 0.05), transparent, rgba(253, 121, 168, 0.05), transparent);
  animation: rotate 20s linear infinite;
}

@keyframes rotate {
  to { transform: rotate(360deg); }
}

.hero-illustration i {
  position: relative;
  z-index: 1;
}

/* ============================================
   FEATURES
   ============================================ */
.features {
  padding: 60px 0;
  background: rgba(255, 255, 255, 0.005);
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}

.feature-card {
  text-align: center;
  padding: 30px 20px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.4s ease;
}

.feature-card:hover {
  transform: translateY(-8px);
  border-color: rgba(108, 92, 231, 0.2);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
}

.feature-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: rgba(108, 92, 231, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 16px;
  transition: all 0.4s ease;
}

.feature-card:hover .feature-icon {
  background: rgba(108, 92, 231, 0.2);
  transform: scale(1.1) rotate(-5deg);
}

.feature-icon i {
  font-size: 28px;
  color: #6c5ce7;
}

.feature-card h4 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 4px;
  color: #fff;
}

.feature-card p {
  font-size: 14px;
  color: #666;
}

/* ============================================
   CATEGORIES
   ============================================ */
.categories {
  padding: 60px 0;
  background: rgba(255, 255, 255, 0.005);
}

.section-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: 32px;
}

.section-header h2 {
  font-size: 28px;
  font-weight: 700;
  background: linear-gradient(180deg, #ffffff 0%, #e0e0e0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  position: relative;
}

.section-header h2::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 40px;
  height: 3px;
  background: linear-gradient(90deg, #6c5ce7, #a29bfe);
  border-radius: 4px;
}

.section-subtitle {
  color: #666;
  font-size: 14px;
  margin-top: 4px;
}

.view-all {
  color: #a29bfe;
  font-weight: 600;
  transition: all 0.3s ease;
  padding: 8px 20px;
  border-radius: 50px;
  border: 1px solid rgba(162, 155, 254, 0.1);
  text-decoration: none;
}

.view-all:hover {
  color: #fff;
  background: rgba(108, 92, 231, 0.1);
  border-color: rgba(108, 92, 231, 0.2);
}

.categories-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 20px;
  margin-top: 24px;
}

.category-card {
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  padding: 28px 16px;
  text-align: center;
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.4s ease;
  cursor: pointer;
}

.category-card:hover {
  transform: translateY(-6px);
  border-color: rgba(108, 92, 231, 0.2);
  background: rgba(108, 92, 231, 0.05);
  box-shadow: 0 8px 30px rgba(108, 92, 231, 0.1);
}

.category-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 12px;
  font-size: 28px;
  color: #fff;
  transition: all 0.4s ease;
}

.category-card:hover .category-icon {
  transform: scale(1.1) rotate(10deg);
}

.category-name {
  font-size: 14px;
  font-weight: 500;
  color: #e0e0e0;
  display: block;
}

.category-count {
  font-size: 12px;
  color: #666;
  margin-top: 4px;
  display: block;
}

/* ============================================
   PRODUCTS
   ============================================ */
.products-section {
  padding: 60px 0;
  background: rgba(255, 255, 255, 0.005);
  border-top: 1px solid rgba(255, 255, 255, 0.02);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 28px;
}

/* ============================================
   BANNERS
   ============================================ */
.category-banners {
  padding: 40px 0;
}

.banners-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}

.banner-card {
  padding: 40px 36px;
  border-radius: 24px;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: space-between;
  transition: all 0.4s ease;
  cursor: pointer;
  min-height: 200px;
}

.banner-card:hover {
  transform: scale(1.02);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
}

.banner-card.smartphones {
  background: linear-gradient(135deg, #0c0c1e, #1a1a3e);
  border: 1px solid rgba(0, 184, 148, 0.15);
}

.banner-card.accessories {
  background: linear-gradient(135deg, #0c0c1e, #2a1a3e);
  border: 1px solid rgba(162, 155, 254, 0.15);
}

.banner-content {
  position: relative;
  z-index: 1;
}

.banner-tag {
  display: inline-block;
  font-size: 13px;
  font-weight: 600;
  color: #a29bfe;
  margin-bottom: 8px;
  padding: 4px 14px;
  background: rgba(162, 155, 254, 0.1);
  border-radius: 50px;
}

.banner-card h3 {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 4px;
  color: #fff;
}

.banner-card p {
  color: #888;
  font-size: 14px;
  margin-bottom: 16px;
}

.banner-icon {
  font-size: 100px;
  opacity: 0.06;
  position: absolute;
  right: 20px;
  bottom: 20px;
  transition: all 0.4s ease;
}

.banner-card:hover .banner-icon {
  opacity: 0.12;
  transform: scale(1.1) rotate(-5deg);
}

/* ============================================
   NEWSLETTER
   ============================================ */
.newsletter {
  padding: 60px 0;
  background: linear-gradient(135deg, rgba(108, 92, 231, 0.05), rgba(162, 155, 254, 0.02));
  border-top: 1px solid rgba(255, 255, 255, 0.03);
}

.newsletter-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
  flex-wrap: wrap;
  max-width: 900px;
  margin: 0 auto;
}

.newsletter-text {
  display: flex;
  align-items: center;
  gap: 20px;
}

.newsletter-icon-wrapper {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: rgba(108, 92, 231, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.newsletter-icon-wrapper i {
  font-size: 28px;
  color: #6c5ce7;
}

.newsletter-text h3 {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
}

.newsletter-text p {
  color: #666;
  font-size: 14px;
  margin-top: 2px;
}

.newsletter-form {
  display: flex;
  gap: 12px;
  flex: 1;
  max-width: 480px;
}

.newsletter-form input {
  flex: 1;
  padding: 14px 24px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 50px;
  color: #fff;
  font-size: 15px;
  transition: all 0.3s ease;
}

.newsletter-form input:focus {
  outline: none;
  border-color: #6c5ce7;
  background: rgba(108, 92, 231, 0.05);
  box-shadow: 0 0 0 4px rgba(108, 92, 231, 0.08);
}

.newsletter-form input::placeholder {
  color: #555;
}

/* ============================================
   BUTTONS
   ============================================ */
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  color: #fff;
  padding: 14px 32px;
  border-radius: 50px;
  font-weight: 600;
  font-size: 15px;
  transition: all 0.3s ease;
  border: none;
  cursor: pointer;
  text-decoration: none;
  position: relative;
  overflow: hidden;
}

.btn-primary::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s ease;
}

.btn-primary:hover::before {
  left: 100%;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(108, 92, 231, 0.4);
}

.btn-secondary {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: transparent;
  color: #a29bfe;
  padding: 14px 32px;
  border-radius: 50px;
  font-weight: 600;
  font-size: 15px;
  border: 2px solid #a29bfe;
  transition: all 0.3s ease;
  text-decoration: none;
}

.btn-secondary:hover {
  background: rgba(162, 155, 254, 0.08);
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(162, 155, 254, 0.15);
}

.btn-small {
  padding: 10px 24px;
  font-size: 13px;
}

/* ============================================
   RESPONSIVE
   ============================================ */
@media (max-width: 992px) {
  .hero-grid {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 40px;
  }

  .hero-content {
    align-items: center;
  }

  .hero-actions {
    justify-content: center;
  }

  .hero-description {
    margin: 0 auto;
  }

  .hero-badge {
    margin: 0 auto;
  }

  .hero-content h1 {
    font-size: 40px;
  }

  .hero-stats {
    justify-content: center;
    gap: 32px;
  }

  .features-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .banners-grid {
    grid-template-columns: 1fr;
  }

  .newsletter-content {
    flex-direction: column;
    text-align: center;
  }

  .newsletter-text {
    flex-direction: column;
  }

  .newsletter-form {
    max-width: 100%;
    width: 100%;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 40px 0;
  }

  .hero-content h1 {
    font-size: 32px;
  }

  .hero-illustration {
    font-size: 60px;
    max-width: 280px;
  }

  .hero-stats {
    flex-direction: column;
    gap: 12px;
    align-items: center;
  }

  .stat-item {
    align-items: center;
  }

  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 16px;
  }

  .categories-grid {
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
    gap: 12px;
  }

  .section-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .banner-card {
    padding: 28px 24px;
    min-height: 150px;
  }

  .banner-card h3 {
    font-size: 18px;
  }

  .banner-icon {
    font-size: 60px;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 16px;
  }

  .hero-content h1 {
    font-size: 26px;
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
    width: 100%;
  }

  .btn-primary,
  .btn-secondary {
    width: 100%;
    justify-content: center;
  }

  .product-grid {
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .categories-grid {
    grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
    gap: 10px;
  }

  .category-card {
    padding: 16px 8px;
  }

  .category-icon {
    width: 48px;
    height: 48px;
    font-size: 20px;
  }

  .category-name {
    font-size: 12px;
  }

  .feature-card {
    padding: 16px;
  }

  .feature-icon {
    width: 48px;
    height: 48px;
  }

  .feature-icon i {
    font-size: 20px;
  }

  .banner-card {
    padding: 20px 16px;
    min-height: 120px;
  }

  .banner-card h3 {
    font-size: 16px;
  }

  .banner-icon {
    font-size: 40px;
  }

  .newsletter-form {
    flex-direction: column;
  }

  .newsletter-form input {
    border-radius: 12px;
  }

  .newsletter-form .btn-primary {
    border-radius: 12px;
    justify-content: center;
  }

  .newsletter-text h3 {
    font-size: 18px;
  }
}
</style>