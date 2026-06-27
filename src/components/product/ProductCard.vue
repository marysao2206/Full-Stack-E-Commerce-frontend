<template>
  <div class="product-card" @click="navigateToProduct">
    <!-- Badge -->
    <div v-if="product.badge" :class="['product-badge', product.badge]">
      {{ product.badge === 'sale' ? 'Sale' : 'New' }}
    </div>
    
    <!-- Image -->
    <div class="product-image">
      <img 
        v-if="product.image" 
        :src="product.image" 
        :alt="product.name"
        loading="lazy"
        @error="handleImageError"
      />
      <div v-else class="image-placeholder">
        <i class="fas fa-box-open"></i>
      </div>
    </div>
    
    <!-- Info -->
    <div class="product-info">
      <h3 class="product-name">{{ product.name }}</h3>
      <p v-if="product.description" class="product-desc">{{ truncateText(product.description, 50) }}</p>
      
      <!-- Rating -->
      <div v-if="product.rating" class="product-rating">
        <i v-for="i in 5" :key="i" 
           class="fas fa-star" 
           :class="{ filled: i <= Math.floor(product.rating) }">
        </i>
        <span class="rating-count">({{ product.reviews || 0 }})</span>
      </div>
      
      <!-- Price -->
      <div class="product-price">
        <span class="current-price">${{ formatPrice(product.price) }}</span>
        <span v-if="product.old_price" class="old-price">${{ formatPrice(product.old_price) }}</span>
      </div>
      
      <!-- Add to Cart Button -->
      <button class="add-to-cart" @click.stop="addToCart">
        <i class="fas fa-shopping-bag"></i> Add to Cart
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router';

interface Product {
  id: number;
  name: string;
  price: number;
  old_price?: number;
  image?: string;
  badge?: 'sale' | 'new';
  description?: string;
  rating?: number;
  reviews?: number;
}

const props = defineProps<{
  product: Product;
}>();

const router = useRouter();

const formatPrice = (price: number) => {
  return price.toFixed(2);
};

const truncateText = (text: string, maxLength: number) => {
  if (text.length <= maxLength) return text;
  return text.substring(0, maxLength) + '...';
};

const handleImageError = (event: Event) => {
  const img = event.target as HTMLImageElement;
  img.style.display = 'none';
  const parent = img.parentElement;
  if (parent) {
    const placeholder = document.createElement('div');
    placeholder.className = 'image-placeholder';
    placeholder.innerHTML = '<i class="fas fa-box-open"></i>';
    parent.appendChild(placeholder);
  }
};

const navigateToProduct = () => {
  router.push(`/product/${props.product.id}`);
};

const addToCart = (event: Event) => {
  event.stopPropagation();
  // Emit event or use store
  console.log('Added to cart:', props.product);
  alert(`Added ${props.product.name} to cart!`);
};
</script>

<style scoped>
.product-card {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
}

.product-card:hover {
  transform: translateY(-4px);
  border-color: rgba(108, 92, 231, 0.3);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.3);
}

.product-image {
  width: 100%;
  aspect-ratio: 1;
  background: rgba(255, 255, 255, 0.02);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  color: #6c5ce7;
  opacity: 0.3;
}

.product-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 4px 12px;
  border-radius: 50px;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  color: #fff;
  z-index: 1;
}

.product-badge.sale {
  background: #e74c3c;
}

.product-badge.new {
  background: #00b894;
}

.product-info {
  padding: 16px;
}

.product-name {
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 4px;
  color: #eee;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 44px;
}

.product-desc {
  font-size: 13px;
  color: #666;
  margin-bottom: 8px;
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-rating {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-bottom: 8px;
}

.product-rating .fa-star {
  color: #555;
  font-size: 13px;
}

.product-rating .fa-star.filled {
  color: #f1c40f;
}

.rating-count {
  font-size: 12px;
  color: #666;
  margin-left: 4px;
}

.product-price {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.current-price {
  font-size: 18px;
  font-weight: 700;
  color: #6c5ce7;
}

.old-price {
  font-size: 14px;
  color: #555;
  text-decoration: line-through;
}

.add-to-cart {
  width: 100%;
  padding: 8px 16px;
  background: rgba(108, 92, 231, 0.1);
  border: 1px solid rgba(108, 92, 231, 0.2);
  border-radius: 8px;
  color: #a29bfe;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.add-to-cart:hover {
  background: rgba(108, 92, 231, 0.2);
  border-color: #6c5ce7;
  color: #fff;
}

@media (max-width: 480px) {
  .product-info {
    padding: 12px;
  }
  
  .product-name {
    font-size: 13px;
    min-height: 36px;
  }
  
  .current-price {
    font-size: 15px;
  }
  
  .add-to-cart {
    font-size: 12px;
    padding: 6px 12px;
  }
}
</style>