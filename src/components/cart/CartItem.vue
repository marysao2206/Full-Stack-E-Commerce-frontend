<template>
  <div class="cart-item">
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
      <button @click="$emit('update-quantity', item.id, -1)" :disabled="item.quantity <= 1">
        <i class="fas fa-minus"></i>
      </button>
      <span>{{ item.quantity }}</span>
      <button @click="$emit('update-quantity', item.id, 1)" :disabled="item.quantity >= (item.stock || 10)">
        <i class="fas fa-plus"></i>
      </button>
    </div>
    <div class="item-total">
      <span class="total-price">${{ (item.price * item.quantity).toFixed(2) }}</span>
    </div>
    <button class="remove-btn" @click="$emit('remove', item.id)">
      <i class="fas fa-trash-alt"></i>
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  item: {
    id: number;
    name: string;
    price: number;
    old_price?: number;
    quantity: number;
    category: string;
    stock?: number;
    image?: string;
  };
}>();

defineEmits<{
  (e: 'update-quantity', id: number, change: number): void;
  (e: 'remove', id: number): void;
}>();
</script>

<style scoped>
.cart-item {
  display: grid;
  grid-template-columns: 80px 1fr auto auto auto;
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
  font-size: 15px;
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
  font-size: 17px;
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

@media (max-width: 768px) {
  .cart-item {
    grid-template-columns: 60px 1fr;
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
</style>