<template>
  <div class="cart-page">
    <div class="container">
      <Breadcrumb :items="['Home', 'Cart']" />

      <div class="page-header">
        <h1>Shopping Cart</h1>
        <p v-if="cartItems.length > 0">{{ cartItems.length }} items in your cart</p>
      </div>

      <div v-if="cartItems.length > 0" class="cart-content">
        <div class="cart-items">
          <div v-for="item in cartItems" :key="item.id" class="cart-item">
            <div class="item-image">
              <img :src="item.image || '/placeholder-product.png'" :alt="item.name" />
            </div>
            <div class="item-details">
              <h4>{{ item.name }}</h4>
              <p class="item-category">{{ item.category }}</p>
              <div class="item-price">
                <span class="current">${{ item.price }}</span>
                <span v-if="item.old_price" class="old">${{ item.old_price }}</span>
              </div>
            </div>
            <div class="item-quantity">
              <button @click="updateQuantity(item.id, -1)" :disabled="item.quantity <= 1">
                <i class="fas fa-minus"></i>
              </button>
              <span>{{ item.quantity }}</span>
              <button @click="updateQuantity(item.id, 1)" :disabled="item.quantity >= (item.stock || 10)">
                <i class="fas fa-plus"></i>
              </button>
            </div>
            <div class="item-total">
              <span class="total-price">${{ (item.price * item.quantity).toFixed(2) }}</span>
            </div>
            <button class="remove-btn" @click="removeItem(item.id)">
              <i class="fas fa-trash-alt"></i>
            </button>
          </div>
        </div>

        <!-- Cart Summary -->
        <div class="cart-summary">
          <h3>Order Summary</h3>
          <div class="summary-row">
            <span>Subtotal</span>
            <span>${{ subtotal.toFixed(2) }}</span>
          </div>
          <div class="summary-row">
            <span>Shipping</span>
            <span>{{ subtotal >= 50 ? 'Free' : '$5.00' }}</span>
          </div>
          <div class="summary-row">
            <span>Tax</span>
            <span>${{ tax.toFixed(2) }}</span>
          </div>
          <div class="summary-row discount" v-if="discount > 0">
            <span>Discount</span>
            <span>-${{ discount.toFixed(2) }}</span>
          </div>
          <div class="summary-total">
            <span>Total</span>
            <span>${{ total.toFixed(2) }}</span>
          </div>

          <div class="promo-code">
            <input type="text" v-model="promoCode" placeholder="Enter promo code" />
            <button @click="applyPromoCode">Apply</button>
          </div>

          <router-link to="/checkout" class="btn-primary btn-checkout">
            <i class="fas fa-lock"></i> Proceed to Checkout
          </router-link>
          <router-link to="/products" class="btn-continue">
            <i class="fas fa-arrow-left"></i> Continue Shopping
          </router-link>
        </div>
      </div>

      <div v-else class="empty-state">
        <i class="fas fa-shopping-bag"></i>
        <h3>Your cart is empty</h3>
        <p>Looks like you haven't added any items to your cart yet</p>
        <router-link to="/products" class="btn-primary">
          <i class="fas fa-arrow-left"></i> Start Shopping
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const cartItems = ref([]);
const promoCode = ref('');
const discount = ref(0);

const subtotal = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.price * item.quantity, 0);
});

const tax = computed(() => {
  return subtotal.value * 0.08;
});

const total = computed(() => {
  return subtotal.value + tax.value - discount.value + (subtotal.value >= 50 ? 0 : 5);
});

const fetchCart = async () => {
  try {
    const response = await api.get('/cart');
    cartItems.value = response.data;
  } catch (error) {
    // Fallback data
    cartItems.value = [
      { id: 1, name: 'MacBook Air M2', price: 949, old_price: 1099, quantity: 1, category: 'Laptops', stock: 15, image: '' },
      { id: 3, name: 'Sony WH-1000XM5', price: 279, old_price: 349, quantity: 2, category: 'Headphones', stock: 20, image: '' },
    ];
  }
};

const updateQuantity = async (id: number, change: number) => {
  const item = cartItems.value.find(i => i.id === id);
  if (!item) return;

  const newQty = item.quantity + change;
  if (newQty < 1 || newQty > (item.stock || 10)) return;

  try {
    await api.put(`/cart/${id}`, { quantity: newQty });
    item.quantity = newQty;
  } catch (error) {
    item.quantity = newQty;
  }
};

const removeItem = async (id: number) => {
  try {
    await api.delete(`/cart/${id}`);
    cartItems.value = cartItems.value.filter(item => item.id !== id);
  } catch (error) {
    cartItems.value = cartItems.value.filter(item => item.id !== id);
  }
};

const applyPromoCode = () => {
  if (promoCode.value.toLowerCase() === 'save20') {
    discount.value = subtotal.value * 0.2;
    alert('Promo code applied! 20% off.');
  } else if (promoCode.value.toLowerCase() === 'freeship') {
    alert('Free shipping applied!');
  } else {
    alert('Invalid promo code.');
  }
  promoCode.value = '';
};

onMounted(() => {
  fetchCart();
});
</script>

<style scoped>
.cart-page {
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

.cart-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 40px;
}

/* ===== CART ITEMS ===== */
.cart-items {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cart-item {
  display: grid;
  grid-template-columns: 100px 1fr auto auto auto;
  gap: 16px;
  align-items: center;
  padding: 16px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

.item-image {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.02);
}

.item-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.item-details h4 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 2px;
}

.item-category {
  font-size: 13px;
  color: #666;
}

.item-price .current {
  font-size: 16px;
  font-weight: 600;
  color: #6c5ce7;
}

.item-price .old {
  font-size: 13px;
  color: #555;
  text-decoration: line-through;
  margin-left: 6px;
}

.item-quantity {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  padding: 4px;
}

.item-quantity button {
  padding: 6px 10px;
  background: transparent;
  border: none;
  color: #aaa;
  cursor: pointer;
  border-radius: 6px;
  transition: all 0.3s ease;
}

.item-quantity button:hover:not(:disabled) {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

.item-quantity button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.item-quantity span {
  min-width: 24px;
  text-align: center;
  font-weight: 600;
}

.item-total .total-price {
  font-size: 18px;
  font-weight: 700;
  color: #fff;
}

.remove-btn {
  padding: 8px;
  background: transparent;
  border: none;
  color: #555;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 8px;
}

.remove-btn:hover {
  color: #e74c3c;
  background: rgba(231, 76, 60, 0.1);
}

/* ===== CART SUMMARY ===== */
.cart-summary {
  position: sticky;
  top: 90px;
  align-self: start;
  padding: 24px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.cart-summary h3 {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 20px;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  color: #888;
  font-size: 15px;
}

.summary-row.discount {
  color: #00b894;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  padding: 16px 0;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 20px;
  font-weight: 700;
}

.promo-code {
  display: flex;
  gap: 8px;
  margin: 16px 0;
}

.promo-code input {
  flex: 1;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  color: #fff;
  font-size: 14px;
}

.promo-code input:focus {
  outline: none;
  border-color: #6c5ce7;
}

.promo-code button {
  padding: 10px 20px;
  background: rgba(108, 92, 231, 0.1);
  border: 1px solid rgba(108, 92, 231, 0.2);
  border-radius: 8px;
  color: #a29bfe;
  cursor: pointer;
  transition: all 0.3s ease;
}

.promo-code button:hover {
  background: rgba(108, 92, 231, 0.2);
}

.btn-checkout {
  width: 100%;
  justify-content: center;
  margin-top: 12px;
}

.btn-continue {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 12px;
  color: #888;
  font-size: 14px;
  transition: color 0.3s ease;
  text-decoration: none;
  margin-top: 8px;
}

.btn-continue:hover {
  color: #fff;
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

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .cart-content {
    grid-template-columns: 1fr;
  }

  .cart-summary {
    position: relative;
    top: 0;
  }
}

@media (max-width: 768px) {
  .cart-item {
    grid-template-columns: 80px 1fr;
    grid-template-rows: auto auto auto;
    gap: 12px;
  }

  .item-details {
    grid-column: 2;
    grid-row: 1;
  }

  .item-quantity {
    grid-column: 2;
    grid-row: 2;
    justify-self: start;
  }

  .item-total {
    grid-column: 2;
    grid-row: 3;
    justify-self: start;
  }

  .remove-btn {
    grid-column: 1;
    grid-row: 1;
    justify-self: end;
  }
}

@media (max-width: 480px) {
  .cart-item {
    grid-template-columns: 60px 1fr;
  }

  .item-image {
    width: 60px;
    height: 60px;
  }

  .item-details h4 {
    font-size: 14px;
  }
}
</style>