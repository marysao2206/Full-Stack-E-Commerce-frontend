<template>
  <div class="orders-page">
    <div class="container">
      <Breadcrumb :items="['Home', 'Orders']" />

      <div class="page-header">
        <h1>Order History</h1>
        <p>{{ orders.length }} orders placed</p>
      </div>

      <div v-if="orders.length > 0" class="orders-list">
        <div v-for="order in orders" :key="order.id" class="order-card">
          <div class="order-header">
            <div class="order-info">
              <span class="order-number">Order #{{ order.id }}</span>
              <span class="order-date">{{ formatDate(order.date) }}</span>
            </div>
            <span :class="['order-status', order.status.toLowerCase()]">
              {{ order.status }}
            </span>
          </div>

          <div class="order-items">
            <div v-for="item in order.items" :key="item.id" class="order-item">
              <img :src="item.image || '/placeholder-product.png'" :alt="item.name" />
              <div>
                <h4>{{ item.name }}</h4>
                <p>Qty: {{ item.quantity }} × ${{ item.price }}</p>
              </div>
              <span class="item-total">${{ (item.price * item.quantity).toFixed(2) }}</span>
            </div>
          </div>

          <div class="order-footer">
            <div class="order-total">
              <span>Total</span>
              <span class="total-amount">${{ order.total.toFixed(2) }}</span>
            </div>
            <div class="order-actions">
              <button class="btn-secondary btn-small" @click="viewOrder(order.id)">
                <i class="fas fa-eye"></i> View Details
              </button>
              <button v-if="order.status === 'Delivered'" class="btn-primary btn-small" @click="reorder(order.id)">
                <i class="fas fa-redo"></i> Reorder
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else class="empty-state">
        <i class="fas fa-box-open"></i>
        <h3>No orders yet</h3>
        <p>You haven't placed any orders. Start shopping now!</p>
        <router-link to="/products" class="btn-primary">
          <i class="fas fa-arrow-left"></i> Start Shopping
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const router = useRouter();
const orders = ref([]);

const fetchOrders = async () => {
  try {
    const response = await api.get('/orders');
    orders.value = response.data;
  } catch (error) {
    // Fallback data
    orders.value = [
      {
        id: 1001,
        date: '2024-01-15T10:30:00',
        status: 'Delivered',
        total: 1228.00,
        items: [
          { id: 1, name: 'MacBook Air M2', price: 949, quantity: 1, image: '' },
          { id: 3, name: 'Sony WH-1000XM5', price: 279, quantity: 1, image: '' },
        ]
      },
      {
        id: 1002,
        date: '2024-01-10T14:20:00',
        status: 'Processing',
        total: 399.00,
        items: [
          { id: 4, name: 'Apple Watch Series 9', price: 399, quantity: 1, image: '' },
        ]
      },
    ];
  }
};

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString('en-US', {
    month: 'long',
    day: 'numeric',
    year: 'numeric'
  });
};

const viewOrder = (id: number) => {
  router.push(`/orders/${id}`);
};

const reorder = (id: number) => {
  alert(`Reordering order #${id}`);
};

onMounted(() => {
  fetchOrders();
});
</script>

<style scoped>
.orders-page {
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

.orders-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.order-card {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  padding: 24px;
  transition: all 0.3s ease;
}

.order-card:hover {
  border-color: rgba(108, 92, 231, 0.2);
}

.order-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.order-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.order-number {
  font-weight: 600;
  font-size: 16px;
}

.order-date {
  font-size: 14px;
  color: #666;
}

.order-status {
  padding: 4px 16px;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 600;
}

.order-status.delivered {
  background: rgba(0, 184, 148, 0.1);
  color: #00b894;
}

.order-status.processing {
  background: rgba(253, 203, 110, 0.1);
  color: #fdcb6e;
}

.order-status.shipped {
  background: rgba(9, 132, 227, 0.1);
  color: #0984e3;
}

.order-status.cancelled {
  background: rgba(231, 76, 60, 0.1);
  color: #e74c3c;
}

.order-items {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 16px;
}

.order-item {
  display: flex;
  align-items: center;
  gap: 16px;
}

.order-item img {
  width: 48px;
  height: 48px;
  border-radius: 8px;
  object-fit: cover;
  background: rgba(255, 255, 255, 0.02);
}

.order-item h4 {
  font-size: 14px;
  font-weight: 500;
}

.order-item p {
  font-size: 13px;
  color: #666;
}

.order-item .item-total {
  margin-left: auto;
  font-weight: 600;
}

.order-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.order-total {
  display: flex;
  flex-direction: column;
}

.order-total span {
  font-size: 13px;
  color: #666;
}

.order-total .total-amount {
  font-size: 20px;
  font-weight: 700;
  color: #6c5ce7;
}

.order-actions {
  display: flex;
  gap: 12px;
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

@media (max-width: 768px) {
  .order-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .order-footer {
    flex-direction: column;
    align-items: stretch;
    gap: 16px;
  }

  .order-actions {
    justify-content: stretch;
  }

  .order-actions button {
    flex: 1;
  }
}
</style>