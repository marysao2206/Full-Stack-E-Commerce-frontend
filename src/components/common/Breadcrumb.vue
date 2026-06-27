<template>
  <nav class="breadcrumb" aria-label="Breadcrumb">
    <ol class="breadcrumb-list">
      <li v-for="(item, index) in items" :key="index" class="breadcrumb-item">
        <router-link v-if="index < items.length - 1" :to="getRoute(item)" class="breadcrumb-link">
          {{ item }}
        </router-link>
        <span v-else class="breadcrumb-current">{{ item }}</span>
        <span v-if="index < items.length - 1" class="breadcrumb-separator">/</span>
      </li>
    </ol>
  </nav>
</template>

<script setup lang="ts">
interface Props {
  items: string[];
}

const props = defineProps<Props>();

const getRoute = (item: string) => {
  const routes: Record<string, string> = {
    'Home': '/',
    'Products': '/products',
    'Cart': '/cart',
    'Wishlist': '/wishlist',
    'Profile': '/profile',
    'Orders': '/orders',
    'Checkout': '/checkout',
    'Login': '/login',
    'Register': '/register',
  };
  return routes[item] || '/';
};
</script>

<style scoped>
.breadcrumb {
  padding: 12px 0;
  margin-bottom: 16px;
}

.breadcrumb-list {
  display: flex;
  align-items: center;
  gap: 8px;
  list-style: none;
  flex-wrap: wrap;
}

.breadcrumb-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
}

.breadcrumb-link {
  color: #888;
  text-decoration: none;
  transition: color 0.3s ease;
}

.breadcrumb-link:hover {
  color: #a29bfe;
}

.breadcrumb-current {
  color: #fff;
  font-weight: 500;
}

.breadcrumb-separator {
  color: #444;
  font-size: 12px;
}

@media (max-width: 480px) {
  .breadcrumb {
    padding: 8px 0;
    margin-bottom: 8px;
  }
  
  .breadcrumb-item {
    font-size: 12px;
  }
}
</style>