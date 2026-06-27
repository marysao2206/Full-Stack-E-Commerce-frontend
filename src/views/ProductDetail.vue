<template>
  <div class="product-detail">
    <div class="container">
      <!-- Breadcrumb -->
      <Breadcrumb :items="['Home', 'Products', product?.name || 'Product']" />

      <div v-if="loading" class="loading-state">
        <i class="fas fa-spinner fa-spin"></i>
        <p>Loading product...</p>
      </div>

      <div v-else-if="product" class="detail-grid">
        <!-- Product Images -->
        <div class="product-images">
          <div class="main-image">
            <img
              :src="product.image || '/placeholder-product.png'"
              :alt="product.name"
            />
            <span v-if="product.badge" :class="['badge', product.badge]">
              {{ product.badge }}
            </span>
          </div>
          <div class="thumbnail-list">
            <div
              v-for="(img, index) in product.images || []"
              :key="index"
              class="thumbnail"
              @click="currentImage = index"
              :class="{ active: currentImage === index }"
            >
              <img :src="img" :alt="`${product.name} ${index + 1}`" />
            </div>
          </div>
        </div>

        <!-- Product Info -->
        <div class="product-info">
          <div class="product-category">{{ product.category }}</div>
          <h1>{{ product.name }}</h1>

          <!-- Rating -->
          <div class="product-rating">
            <div class="stars">
              <i v-for="i in 5" :key="i" class="fas fa-star" :class="{ filled: i <= Math.floor(product.rating || 0) }"></i>
            </div>
            <span class="rating-value">{{ product.rating || 0 }}/5</span>
            <span class="reviews-count">({{ product.reviews || 0 }} reviews)</span>
          </div>

          <!-- Price -->
          <div class="product-price">
            <span class="current">${{ product.price }}</span>
            <span v-if="product.old_price" class="old">${{ product.old_price }}</span>
            <span v-if="product.old_price" class="discount">
              Save {{ Math.round(((product.old_price - product.price) / product.old_price) * 100) }}%
            </span>
          </div>

          <!-- Description -->
          <p class="product-description">{{ product.description }}</p>

          <!-- Stock -->
          <div class="product-stock">
            <span :class="['stock-badge', product.stock > 0 ? 'in-stock' : 'out-of-stock']">
              {{ product.stock > 0 ? `In Stock (${product.stock} left)` : 'Out of Stock' }}
            </span>
          </div>

          <!-- Key Features -->
          <div v-if="product.features" class="product-features">
            <h4>Key Features</h4>
            <ul>
              <li v-for="feature in product.features" :key="feature">
                <i class="fas fa-check"></i> {{ feature }}
              </li>
            </ul>
          </div>

          <!-- Quantity & Actions -->
          <div class="product-actions">
            <div class="quantity-selector">
              <button @click="decrementQuantity" :disabled="quantity <= 1">
                <i class="fas fa-minus"></i>
              </button>
              <span>{{ quantity }}</span>
              <button @click="incrementQuantity" :disabled="quantity >= (product.stock || 0)">
                <i class="fas fa-plus"></i>
              </button>
            </div>

            <button
              class="btn-primary btn-add-to-cart"
              :disabled="product.stock === 0"
              @click="addToCart"
            >
              <i class="fas fa-shopping-bag"></i> Add to Cart
            </button>

            <button
              class="btn-wishlist"
              @click="toggleWishlist"
              :class="{ active: isInWishlist }"
            >
              <i :class="isInWishlist ? 'fas fa-heart' : 'far fa-heart'"></i>
            </button>
          </div>

          <!-- Additional Info -->
          <div class="product-meta">
            <div class="meta-item">
              <i class="fas fa-tag"></i>
              <span>SKU: {{ product.sku || 'N/A' }}</span>
            </div>
            <div class="meta-item">
              <i class="fas fa-box"></i>
              <span>Category: {{ product.category }}</span>
            </div>
          </div>

          <!-- Share -->
          <div class="product-share">
            <span>Share:</span>
            <button @click="shareProduct('facebook')"><i class="fab fa-facebook-f"></i></button>
            <button @click="shareProduct('twitter')"><i class="fab fa-twitter"></i></button>
            <button @click="shareProduct('pinterest')"><i class="fab fa-pinterest-p"></i></button>
            <button @click="shareProduct('whatsapp')"><i class="fab fa-whatsapp"></i></button>
          </div>
        </div>
      </div>

      <!-- Reviews Section -->
      <div v-if="product" class="reviews-section">
        <div class="section-header">
          <h3>Customer Reviews</h3>
          <button class="btn-secondary btn-small" @click="showReviewModal = true">
            Write a Review
          </button>
        </div>

        <div class="reviews-summary">
          <div class="rating-breakdown">
            <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="rating-bar">
              <span>{{ star }} ★</span>
              <div class="bar-track">
                <div class="bar-fill" :style="{ width: getRatingPercentage(star) + '%' }"></div>
              </div>
              <span>{{ getReviewCount(star) }}</span>
            </div>
          </div>
        </div>

        <div class="reviews-list">
          <div v-for="review in reviews" :key="review.id" class="review-item">
            <div class="review-header">
              <div class="reviewer-info">
                <div class="avatar">{{ review.user.charAt(0) }}</div>
                <div>
                  <div class="reviewer-name">{{ review.user }}</div>
                  <div class="review-date">{{ formatDate(review.date) }}</div>
                </div>
              </div>
              <div class="review-rating">
                <i v-for="i in 5" :key="i" class="fas fa-star" :class="{ filled: i <= review.rating }"></i>
              </div>
            </div>
            <div class="review-content">
              <h4>{{ review.title }}</h4>
              <p>{{ review.content }}</p>
            </div>
            <div v-if="review.images" class="review-images">
              <img v-for="img in review.images" :key="img" :src="img" alt="Review image" />
            </div>
          </div>
        </div>
      </div>

      <!-- Related Products -->
      <div v-if="relatedProducts.length > 0" class="related-products">
        <div class="section-header">
          <h3>You Might Also Like</h3>
          <router-link to="/products" class="view-all">View All →</router-link>
        </div>
        <div class="product-grid">
          <ProductCard
            v-for="product in relatedProducts"
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import ProductCard from '@/components/product/ProductCard.vue';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const route = useRoute();
const loading = ref(false);
const product = ref<any>(null);
const quantity = ref(1);
const currentImage = ref(0);
const isInWishlist = ref(false);
const showReviewModal = ref(false);
const reviews = ref([]);
const relatedProducts = ref([]);

const addToCart = () => {
  // Add to cart logic
  alert(`Added ${quantity.value} x ${product.value.name} to cart!`);
};

const toggleWishlist = () => {
  isInWishlist.value = !isInWishlist.value;
  // API call to toggle wishlist
};

const incrementQuantity = () => {
  if (quantity.value < (product.value?.stock || 0)) {
    quantity.value++;
  }
};

const decrementQuantity = () => {
  if (quantity.value > 1) {
    quantity.value--;
  }
};

const getRatingPercentage = (star: number) => {
  const total = reviews.value.length;
  if (total === 0) return 0;
  const count = reviews.value.filter(r => r.rating === star).length;
  return (count / total) * 100;
};

const getReviewCount = (star: number) => {
  return reviews.value.filter(r => r.rating === star).length;
};

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });
};

const shareProduct = (platform: string) => {
  const url = window.location.href;
  const text = `Check out ${product.value.name} on Shopiyo!`;
  const shareUrls = {
    facebook: `https://www.facebook.com/sharer/sharer.php?u=${encodeURIComponent(url)}`,
    twitter: `https://twitter.com/intent/tweet?text=${encodeURIComponent(text)}&url=${encodeURIComponent(url)}`,
    pinterest: `https://pinterest.com/pin/create/button/?url=${encodeURIComponent(url)}&description=${encodeURIComponent(text)}`,
    whatsapp: `https://api.whatsapp.com/send?text=${encodeURIComponent(text + ' ' + url)}`,
  };
  window.open(shareUrls[platform], '_blank');
};

const fetchProduct = async () => {
  const id = route.params.id;
  loading.value = true;
  try {
    const response = await api.get(`/products/${id}`);
    product.value = response.data;
    reviews.value = response.data.reviews || [
      { id: 1, user: 'John D.', rating: 5, title: 'Amazing product!', content: 'Really love this, highly recommend.', date: '2024-01-15' },
      { id: 2, user: 'Sarah M.', rating: 4, title: 'Great value', content: 'Good quality for the price.', date: '2024-01-12' },
    ];
    relatedProducts.value = response.data.related || [];
  } catch (error) {
    // Fallback
    product.value = {
      id: 1,
      name: 'MacBook Air M2',
      price: 949,
      old_price: 1099,
      category: 'Laptops',
      rating: 4.5,
      reviews: 128,
      stock: 15,
      badge: 'sale',
      description: 'The most powerful MacBook Air ever with the M2 chip, featuring a stunning Liquid Retina display, up to 18 hours of battery life, and a silent, fanless design.',
      features: ['M2 Chip with 8-core CPU', 'Up to 18 hours battery life', 'Liquid Retina display', 'Silent, fanless design'],
      sku: 'MB-AIR-M2-2024',
      image: '',
    };
    reviews.value = [
      { id: 1, user: 'John D.', rating: 5, title: 'Amazing product!', content: 'Really love this, highly recommend.', date: '2024-01-15' },
    ];
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchProduct();
});
</script>

<style scoped>
.product-detail {
  padding: 30px 0 60px;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  margin-top: 24px;
}

/* ===== IMAGES ===== */
.product-images {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.main-image {
  position: relative;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  overflow: hidden;
  aspect-ratio: 1;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.main-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.main-image .badge {
  position: absolute;
  top: 16px;
  left: 16px;
  padding: 4px 16px;
  border-radius: 50px;
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  color: #fff;
}

.badge.sale {
  background: #e74c3c;
}

.badge.new {
  background: #00b894;
}

.thumbnail-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.thumbnail {
  aspect-ratio: 1;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.3s ease;
}

.thumbnail:hover {
  border-color: rgba(108, 92, 231, 0.3);
}

.thumbnail.active {
  border-color: #6c5ce7;
}

.thumbnail img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* ===== PRODUCT INFO ===== */
.product-category {
  color: #a29bfe;
  font-size: 14px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.product-info h1 {
  font-size: 32px;
  font-weight: 700;
  margin: 8px 0 16px;
}

.product-rating {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.stars {
  display: flex;
  gap: 2px;
}

.stars .fa-star {
  color: #555;
}

.stars .fa-star.filled {
  color: #f1c40f;
}

.rating-value {
  font-weight: 600;
  color: #fff;
}

.reviews-count {
  color: #666;
  font-size: 14px;
}

.product-price {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.product-price .current {
  font-size: 32px;
  font-weight: 700;
  color: #6c5ce7;
}

.product-price .old {
  font-size: 20px;
  color: #555;
  text-decoration: line-through;
}

.product-price .discount {
  background: rgba(231, 76, 60, 0.15);
  color: #e74c3c;
  padding: 2px 12px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
}

.product-description {
  color: #888;
  font-size: 16px;
  line-height: 1.7;
  margin-bottom: 20px;
}

.stock-badge {
  display: inline-block;
  padding: 4px 16px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
}

.stock-badge.in-stock {
  color: #00b894;
  background: rgba(0, 184, 148, 0.1);
}

.stock-badge.out-of-stock {
  color: #e74c3c;
  background: rgba(231, 76, 60, 0.1);
}

/* ===== FEATURES ===== */
.product-features {
  margin: 20px 0;
}

.product-features h4 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
}

.product-features ul {
  list-style: none;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px 20px;
}

.product-features ul li {
  font-size: 14px;
  color: #aaa;
  display: flex;
  align-items: center;
  gap: 8px;
}

.product-features ul li i {
  color: #00b894;
}

/* ===== ACTIONS ===== */
.product-actions {
  display: flex;
  align-items: center;
  gap: 16px;
  margin: 24px 0;
  flex-wrap: wrap;
}

.quantity-selector {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 4px;
}

.quantity-selector button {
  padding: 10px 14px;
  background: transparent;
  border: none;
  color: #aaa;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.quantity-selector button:hover:not(:disabled) {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

.quantity-selector button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.quantity-selector span {
  min-width: 30px;
  text-align: center;
  font-weight: 600;
  font-size: 18px;
}

.btn-add-to-cart {
  flex: 1;
  min-width: 160px;
  justify-content: center;
}

.btn-wishlist {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: #aaa;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 20px;
}

.btn-wishlist:hover {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

.btn-wishlist.active {
  background: rgba(231, 76, 60, 0.1);
  color: #e74c3c;
  border-color: rgba(231, 76, 60, 0.2);
}

/* ===== META ===== */
.product-meta {
  display: flex;
  gap: 24px;
  padding: 16px 0;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #666;
  font-size: 14px;
}

.meta-item i {
  color: #555;
}

/* ===== SHARE ===== */
.product-share {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 16px;
}

.product-share span {
  color: #666;
  font-size: 14px;
}

.product-share button {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.06);
  color: #888;
  cursor: pointer;
  transition: all 0.3s ease;
}

.product-share button:hover {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

/* ===== REVIEWS ===== */
.reviews-section {
  margin-top: 60px;
  padding-top: 40px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.reviews-summary {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 40px;
  margin: 20px 0 40px;
}

.rating-bar {
  display: flex;
  align-items: center;
  gap: 12px;
}

.rating-bar span:first-child {
  min-width: 40px;
  font-size: 14px;
  color: #888;
}

.bar-track {
  flex: 1;
  height: 6px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 4px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #f1c40f, #f39c12);
  border-radius: 4px;
}

.rating-bar span:last-child {
  min-width: 30px;
  font-size: 14px;
  color: #555;
}

.review-item {
  padding: 20px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.03);
}

.review-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 8px;
}

.reviewer-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: #fff;
  text-transform: uppercase;
}

.reviewer-name {
  font-weight: 600;
}

.review-date {
  font-size: 13px;
  color: #666;
}

.review-rating {
  display: flex;
  gap: 2px;
}

.review-rating .fa-star {
  color: #555;
  font-size: 14px;
}

.review-rating .fa-star.filled {
  color: #f1c40f;
}

.review-content h4 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 4px;
}

.review-content p {
  color: #888;
  font-size: 15px;
}

.review-images {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.review-images img {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  object-fit: cover;
}

/* ===== RELATED ===== */
.related-products {
  margin-top: 60px;
  padding-top: 40px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 24px;
  margin-top: 20px;
}

/* ===== LOADING ===== */
.loading-state {
  text-align: center;
  padding: 80px 20px;
}

.loading-state i {
  font-size: 48px;
  color: #6c5ce7;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .detail-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .reviews-summary {
    grid-template-columns: 1fr;
    gap: 20px;
  }
}

@media (max-width: 768px) {
  .product-info h1 {
    font-size: 26px;
  }

  .product-price .current {
    font-size: 26px;
  }

  .product-features ul {
    grid-template-columns: 1fr;
  }

  .product-actions {
    flex-wrap: wrap;
  }

  .btn-add-to-cart {
    min-width: 120px;
  }

  .product-meta {
    flex-direction: column;
    gap: 8px;
  }

  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  }
}

@media (max-width: 480px) {
  .detail-grid {
    gap: 24px;
  }

  .thumbnail-list {
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
  }

  .product-actions {
    flex-direction: column;
    align-items: stretch;
  }

  .quantity-selector {
    justify-content: center;
  }

  .btn-add-to-cart {
    width: 100%;
  }

  .btn-wishlist {
    align-self: center;
  }
}
</style>