<template>
  <div class="checkout-page">
    <div class="container">
      <Breadcrumb :items="['Home', 'Cart', 'Checkout']" />

      <div class="page-header">
        <h1>Checkout</h1>
      </div>

      <div class="checkout-grid">
        <!-- Checkout Form -->
        <div class="checkout-form">
          <form @submit.prevent="placeOrder">
            <!-- Shipping Info -->
            <div class="form-section">
              <h3>Shipping Information</h3>
              <div class="form-row">
                <div class="form-group">
                  <label>First Name</label>
                  <input type="text" v-model="shipping.firstName" required />
                </div>
                <div class="form-group">
                  <label>Last Name</label>
                  <input type="text" v-model="shipping.lastName" required />
                </div>
              </div>
              <div class="form-group">
                <label>Email Address</label>
                <input type="email" v-model="shipping.email" required />
              </div>
              <div class="form-group">
                <label>Phone Number</label>
                <input type="tel" v-model="shipping.phone" required />
              </div>
              <div class="form-group">
                <label>Street Address</label>
                <input type="text" v-model="shipping.address" required />
              </div>
              <div class="form-row">
                <div class="form-group">
                  <label>City</label>
                  <input type="text" v-model="shipping.city" required />
                </div>
                <div class="form-group">
                  <label>State/Province</label>
                  <input type="text" v-model="shipping.state" required />
                </div>
              </div>
              <div class="form-row">
                <div class="form-group">
                  <label>ZIP/Postal Code</label>
                  <input type="text" v-model="shipping.zip" required />
                </div>
                <div class="form-group">
                  <label>Country</label>
                  <select v-model="shipping.country" required>
                    <option value="US">United States</option>
                    <option value="CA">Canada</option>
                    <option value="UK">United Kingdom</option>
                    <option value="AU">Australia</option>
                  </select>
                </div>
              </div>
            </div>

            <!-- Payment Method -->
            <div class="form-section">
              <h3>Payment Method</h3>
              <div class="payment-methods">
                <label class="payment-option">
                  <input type="radio" value="card" v-model="paymentMethod" />
                  <i class="fas fa-credit-card"></i> Credit Card
                </label>
                <label class="payment-option">
                  <input type="radio" value="paypal" v-model="paymentMethod" />
                  <i class="fab fa-paypal"></i> PayPal
                </label>
              </div>

              <div v-if="paymentMethod === 'card'" class="card-details">
                <div class="form-group">
                  <label>Card Number</label>
                  <input type="text" v-model="card.number" placeholder="1234 5678 9012 3456" required />
                </div>
                <div class="form-row">
                  <div class="form-group">
                    <label>Expiry Date</label>
                    <input type="text" v-model="card.expiry" placeholder="MM/YY" required />
                  </div>
                  <div class="form-group">
                    <label>CVV</label>
                    <input type="text" v-model="card.cvv" placeholder="123" required />
                  </div>
                </div>
                <div class="form-group">
                  <label>Cardholder Name</label>
                  <input type="text" v-model="card.name" required />
                </div>
              </div>
            </div>

            <!-- Order Notes -->
            <div class="form-section">
              <h3>Order Notes (Optional)</h3>
              <div class="form-group">
                <textarea v-model="notes" rows="3" placeholder="Any special delivery instructions?"></textarea>
              </div>
            </div>

            <button type="submit" class="btn-primary btn-place-order" :disabled="loading">
              <span v-if="loading"><i class="fas fa-spinner fa-spin"></i> Placing Order...</span>
              <span v-else><i class="fas fa-check"></i> Place Order</span>
            </button>
          </form>
        </div>

        <!-- Order Summary -->
        <div class="order-summary">
          <h3>Order Summary</h3>
          <div class="summary-items">
            <div v-for="item in cartItems" :key="item.id" class="summary-item">
              <span class="item-name">{{ item.name }} × {{ item.quantity }}</span>
              <span class="item-price">${{ (item.price * item.quantity).toFixed(2) }}</span>
            </div>
          </div>

          <div class="summary-details">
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
            <div class="summary-total">
              <span>Total</span>
              <span>${{ total.toFixed(2) }}</span>
            </div>
          </div>

          <div class="trust-badges">
            <div>
              <i class="fas fa-lock"></i>
              <span>Secure Checkout</span>
            </div>
            <div>
              <i class="fas fa-undo-alt"></i>
              <span>30 Day Returns</span>
            </div>
            <div>
              <i class="fas fa-headset"></i>
              <span>24/7 Support</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const router = useRouter();
const loading = ref(false);
const paymentMethod = ref('card');

const shipping = ref({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  address: '',
  city: '',
  state: '',
  zip: '',
  country: 'US',
});

const card = ref({
  number: '',
  expiry: '',
  cvv: '',
  name: '',
});

const notes = ref('');
const cartItems = ref([]);

const subtotal = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.price * item.quantity, 0);
});

const tax = computed(() => {
  return subtotal.value * 0.08;
});

const total = computed(() => {
  return subtotal.value + tax.value + (subtotal.value >= 50 ? 0 : 5);
});

const fetchCart = async () => {
  try {
    const response = await api.get('/cart');
    cartItems.value = response.data;
  } catch (error) {
    cartItems.value = [
      { id: 1, name: 'MacBook Air M2', price: 949, quantity: 1 },
      { id: 3, name: 'Sony WH-1000XM5', price: 279, quantity: 2 },
    ];
  }
};

const placeOrder = async () => {
  loading.value = true;
  try {
    const orderData = {
      shipping: shipping.value,
      payment: paymentMethod.value,
      notes: notes.value,
      items: cartItems.value,
      total: total.value,
    };

    await api.post('/orders', orderData);
    alert('Order placed successfully!');
    router.push('/orders');
  } catch (error) {
    alert('Order failed. Please try again.');
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchCart();
});
</script>

<style scoped>
.checkout-page {
  padding: 30px 0 60px;
}

.page-header {
  margin: 24px 0 32px;
}

.page-header h1 {
  font-size: 32px;
  font-weight: 700;
}

.checkout-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 40px;
}

/* ===== FORM ===== */
.form-section {
  margin-bottom: 32px;
  padding-bottom: 32px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.form-section h3 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 16px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #aaa;
  margin-bottom: 4px;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  color: #fff;
  font-size: 15px;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #6c5ce7;
  background: rgba(108, 92, 231, 0.05);
}

.form-group textarea {
  resize: vertical;
}

/* ===== PAYMENT ===== */
.payment-methods {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
}

.payment-option {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.payment-option:hover {
  background: rgba(108, 92, 231, 0.05);
}

.payment-option input[type="radio"] {
  accent-color: #6c5ce7;
}

.card-details {
  padding: 16px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

.btn-place-order {
  width: 100%;
  justify-content: center;
  padding: 16px;
  font-size: 18px;
}

/* ===== ORDER SUMMARY ===== */
.order-summary {
  position: sticky;
  top: 90px;
  align-self: start;
  padding: 24px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.order-summary h3 {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 16px;
}

.summary-items {
  margin-bottom: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.summary-item {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  font-size: 15px;
}

.summary-item .item-name {
  color: #aaa;
}

.summary-item .item-price {
  font-weight: 500;
}

.summary-details .summary-row {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  color: #888;
  font-size: 15px;
}

.summary-details .summary-total {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 20px;
  font-weight: 700;
}

/* ===== TRUST BADGES ===== */
.trust-badges {
  display: flex;
  justify-content: space-around;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.trust-badges > div {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  color: #666;
  font-size: 12px;
}

.trust-badges i {
  font-size: 24px;
  color: #6c5ce7;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .checkout-grid {
    grid-template-columns: 1fr;
  }

  .order-summary {
    position: relative;
    top: 0;
  }
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .payment-methods {
    flex-direction: column;
  }
}

@media (max-width: 480px) {
  .trust-badges {
    flex-direction: column;
    gap: 12px;
    align-items: center;
  }
}
</style>