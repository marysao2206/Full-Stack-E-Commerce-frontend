<template>
  <div class="wishlist-page">
    <div class="container">
      <Breadcrumb :items="['Home', 'Wishlist']" />

      <div class="page-header">
        <h1>My Wishlist</h1>
        <p>{{ wishlistItems.length }} items in your wishlist</p>
      </div>

      <div v-if="wishlistItems.length > 0" class="wishlist-grid">
        <div
          v-for="item in wishlistItems"
          :key="item.id"
          class="wishlist-item"
        >
          <div class="item-image">
            <img :src="item.image || '/placeholder-product.png'" :alt="item.name" />
            <button class="remove-btn" @click="removeFromWishlist(item.id)">
              <i class="fas fa-times"></i>
            </button>
          </div>
          <div class="item-details">
            <h3>{{ item.name }}</h3>
            <p class="item-category">{{ item.category }}</p>
            <div class="item-rating">
              <i v-for="i in 5" :key="i" class="fas fa-star" :class="{ filled: i <= Math.floor(item.rating || 0) }"></i>
              <span>({{ item.reviews || 0 }})</span>
            </div>
            <div class="item-price">
              <span class="current">${{ item.price }}</span>
              <span v-if="item.old_price" class="old">${{ item.old_price }}</span>
            </div>
            <button class="btn-primary btn-small" @click="addToCart(item)">
              <i class="fas fa-shopping-bag"></i> Add to Cart
            </button>
          </div>
        </div>
      </div>

      <div v-else class="empty-state">
        <i class="far fa-heart"></i>
        <h3>Your wishlist is empty</h3>
        <p>Start adding your favorite products to your wishlist</p>
        <router-link to="/products" class="btn-primary">
          <i class="fas fa-arrow-left"></i> Start Shopping
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const wishlistItems = ref([]);

const fetchWishlist = async () => {
  try {
    const response = await api.get('/wishlist');
    wishlistItems.value = response.data;
  } catch (error) {
    // Fallback data
    wishlistItems.value = [
      { id: 1, name: 'MacBook Air M2', price: 949, old_price: 1099, category: 'Laptops', rating: 4.5, reviews: 128, image: '' },
      { id: 3, name: 'Sony WH-1000XM5', price: 279, old_price: 349, category: 'Headphones', rating: 4.7, reviews: 76, image: '' },
    ];
  }
};

const removeFromWishlist = async (id: number) => {
  try {
    await api.delete(`/wishlist/${id}`);
    wishlistItems.value = wishlistItems.value.filter(item => item.id !== id);
  } catch (error) {
    wishlistItems.value = wishlistItems.value.filter(item => item.id !== id);
  }
};

const addToCart = (item: any) => {
  alert(`Added ${item.name} to cart!`);
};

onMounted(() => {
  fetchWishlist();
});
</script>

<style scoped>
.wishlist-page {
  padding: 30px 0 60px;
}

.page-header {
  margin: 24px 0 32px;
}

.page-header h1 {
  font-size: 32px;
  font-weight: 700;
}

.page-header p {
  color: #666;
}

.wishlist-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.wishlist-item {
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  overflow: hidden;
  transition: all 0.3s ease;
}

.wishlist-item:hover {
  transform: translateY(-4px);
  border-color: rgba(108, 92, 231, 0.2);
}

.item-image {
  position: relative;
  aspect-ratio: 1;
  background: rgba(255, 255, 255, 0.02);
}

.item-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.remove-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.5);
  border: none;
  color: #fff;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(8px);
}

.remove-btn:hover {
  background: rgba(231, 76, 60, 0.8);
}

.item-details {
  padding: 16px 20px 20px;
}

.item-details h3 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 4px;
}

.item-category {
  color: #666;
  font-size: 13px;
  margin-bottom: 8px;
}

.item-rating {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-bottom: 8px;
}

.item-rating .fa-star {
  color: #555;
  font-size: 13px;
}

.item-rating .fa-star.filled {
  color: #f1c40f;
}

.item-rating span {
  color: #666;
  font-size: 13px;
}

.item-price {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.item-price .current {
  font-size: 20px;
  font-weight: 700;
  color: #6c5ce7;
}

.item-price .old {
  font-size: 14px;
  color: #555;
  text-decoration: line-through;
}

.empty-state {
  text-align: center;
  padding: 80px 20px;
}

.empty-state i {
  font-size: 64px;
  color: rgba(108, 92, 231, 0.2);
  margin-bottom: 16px;
}

.empty-state h3 {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 8px;
}

.empty-state p {
  color: #666;
  margin-bottom: 24px;
}

@media (max-width: 480px) {
  .wishlist-grid {
    grid-template-columns: 1fr;
  }
}
</style>