<template>
  <div class="products-page">
    <div class="container">
      <!-- Breadcrumb -->
      <Breadcrumb :items="['Home', 'Products']" />

      <div class="products-layout">
        <!-- Filters Sidebar -->
        <aside class="filters-sidebar">
          <div class="filter-section">
            <h3>Categories</h3>
            <div class="filter-options">
              <label v-for="cat in categories" :key="cat" class="filter-option">
                <input
                  type="checkbox"
                  :value="cat"
                  v-model="selectedCategories"
                  @change="applyFilters"
                />
                <span>{{ cat }}</span>
                <span class="count">({{ getCategoryCount(cat) }})</span>
              </label>
            </div>
          </div>

          <div class="filter-section">
            <h3>Price Range</h3>
            <div class="price-range">
              <div class="price-inputs">
                <input
                  type="number"
                  v-model="priceMin"
                  placeholder="$ Min"
                  @change="applyFilters"
                />
                <span>—</span>
                <input
                  type="number"
                  v-model="priceMax"
                  placeholder="$ Max"
                  @change="applyFilters"
                />
              </div>
              <input
                type="range"
                min="0"
                max="5000"
                step="50"
                v-model="priceRange"
                @input="applyFilters"
                class="range-slider"
              />
              <div class="price-labels">
                <span>$0</span>
                <span>$5,000+</span>
              </div>
            </div>
          </div>

          <div class="filter-section">
            <h3>Rating</h3>
            <div class="filter-options">
              <label v-for="star in [5, 4, 3, 2, 1]" :key="star" class="filter-option">
                <input
                  type="checkbox"
                  :value="star"
                  v-model="selectedRatings"
                  @change="applyFilters"
                />
                <span>
                  <i v-for="i in star" :key="i" class="fas fa-star filled"></i>
                  <i v-for="i in (5 - star)" :key="i" class="fas fa-star"></i>
                  & up
                </span>
              </label>
            </div>
          </div>

          <div class="filter-section">
            <h3>Availability</h3>
            <div class="filter-options">
              <label class="filter-option">
                <input type="checkbox" v-model="inStock" @change="applyFilters" />
                <span>In Stock</span>
              </label>
              <label class="filter-option">
                <input type="checkbox" v-model="onSale" @change="applyFilters" />
                <span>On Sale</span>
              </label>
            </div>
          </div>

          <button class="btn-clear-filters" @click="clearFilters">
            <i class="fas fa-undo"></i> Clear All Filters
          </button>
        </aside>

        <!-- Main Content -->
        <div class="products-main">
          <!-- Toolbar -->
          <div class="products-toolbar">
            <div class="search-box">
              <i class="fas fa-search"></i>
              <input
                type="text"
                v-model="searchQuery"
                placeholder="Search products..."
                @input="applyFilters"
              />
            </div>
            <div class="toolbar-actions">
              <div class="sort-options">
                <select v-model="sortBy" @change="applyFilters">
                  <option value="newest">Newest</option>
                  <option value="price_low">Price: Low to High</option>
                  <option value="price_high">Price: High to Low</option>
                  <option value="popular">Most Popular</option>
                  <option value="rating">Highest Rated</option>
                </select>
              </div>
              <button class="view-toggle" @click="viewMode = viewMode === 'grid' ? 'list' : 'grid'">
                <i :class="viewMode === 'grid' ? 'fas fa-list' : 'fas fa-th'"></i>
              </button>
            </div>
          </div>

          <!-- Results Stats -->
          <div class="results-stats">
            <span>Showing {{ filteredProducts.length }} products</span>
            <span v-if="filteredProducts.length > 0" class="results-count">
              Page {{ currentPage }} of {{ totalPages }}
            </span>
          </div>

          <!-- Products -->
          <div v-if="!loading" :class="['product-grid', viewMode === 'list' ? 'list-view' : '']">
            <ProductCard
              v-for="product in paginatedProducts"
              :key="product.id"
              :product="product"
              :view-mode="viewMode"
            />
          </div>
          <div v-else class="loading-state">
            <i class="fas fa-spinner fa-spin"></i>
            <p>Loading products...</p>
          </div>

          <!-- Empty State -->
          <div v-if="!loading && filteredProducts.length === 0" class="empty-state">
            <i class="fas fa-search"></i>
            <h3>No products found</h3>
            <p>Try adjusting your filters or search terms</p>
            <button class="btn-primary" @click="clearFilters">Clear Filters</button>
          </div>

          <!-- Pagination -->
          <div v-if="filteredProducts.length > 0" class="pagination">
            <button
              @click="currentPage = 1"
              :disabled="currentPage === 1"
            >
              <i class="fas fa-angle-double-left"></i>
            </button>
            <button
              @click="currentPage--"
              :disabled="currentPage === 1"
            >
              <i class="fas fa-chevron-left"></i>
            </button>

            <div class="page-numbers">
              <button
                v-for="page in visiblePages"
                :key="page"
                @click="currentPage = page"
                :class="['page-number', { active: currentPage === page }]"
              >
                {{ page }}
              </button>
            </div>

            <button
              @click="currentPage++"
              :disabled="currentPage === totalPages"
            >
              <i class="fas fa-chevron-right"></i>
            </button>
            <button
              @click="currentPage = totalPages"
              :disabled="currentPage === totalPages"
            >
              <i class="fas fa-angle-double-right"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue';
import { useRoute } from 'vue-router';
import ProductCard from '@/components/product/ProductCard.vue';
import Breadcrumb from '@/components/common/Breadcrumb.vue';
import api from '@/axios';

const route = useRoute();
const loading = ref(false);
const allProducts = ref([]);
const searchQuery = ref('');
const sortBy = ref('newest');
const viewMode = ref<'grid' | 'list'>('grid');
const selectedCategories = ref<string[]>([]);
const selectedRatings = ref<number[]>([]);
const priceMin = ref<number | null>(null);
const priceMax = ref<number | null>(null);
const priceRange = ref(5000);
const inStock = ref(false);
const onSale = ref(false);
const currentPage = ref(1);
const itemsPerPage = 12;

const categories = ['Laptops', 'Smartphones', 'Headphones', 'Smartwatches', 'Cameras', 'Accessories', 'Gaming', 'Speakers'];

const filteredProducts = computed(() => {
  let products = [...allProducts.value];

  // Search
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    products = products.filter(p =>
      p.name.toLowerCase().includes(query) ||
      p.description?.toLowerCase().includes(query) ||
      p.category?.toLowerCase().includes(query)
    );
  }

  // Categories
  if (selectedCategories.value.length > 0) {
    products = products.filter(p =>
      selectedCategories.value.includes(p.category)
    );
  }

  // Price
  if (priceMin.value !== null && priceMin.value > 0) {
    products = products.filter(p => p.price >= priceMin.value);
  }
  if (priceMax.value !== null && priceMax.value > 0) {
    products = products.filter(p => p.price <= priceMax.value);
  }

  // Ratings
  if (selectedRatings.value.length > 0) {
    const minRating = Math.min(...selectedRatings.value);
    products = products.filter(p => (p.rating || 0) >= minRating);
  }

  // Availability
  if (inStock.value) {
    products = products.filter(p => p.stock > 0);
  }
  if (onSale.value) {
    products = products.filter(p => p.old_price && p.old_price > p.price);
  }

  // Sort
  switch (sortBy.value) {
    case 'price_low':
      products.sort((a, b) => a.price - b.price);
      break;
    case 'price_high':
      products.sort((a, b) => b.price - a.price);
      break;
    case 'rating':
      products.sort((a, b) => (b.rating || 0) - (a.rating || 0));
      break;
    case 'popular':
      products.sort((a, b) => (b.sales || 0) - (a.sales || 0));
      break;
    default:
      products.sort((a, b) => new Date(b.created_at).getTime() - new Date(a.created_at).getTime());
  }

  return products;
});

const totalPages = computed(() => Math.ceil(filteredProducts.value.length / itemsPerPage));

const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  const end = start + itemsPerPage;
  return filteredProducts.value.slice(start, end);
});

const visiblePages = computed(() => {
  const pages = [];
  const total = totalPages.value;
  const current = currentPage.value;

  if (total <= 7) {
    for (let i = 1; i <= total; i++) pages.push(i);
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i);
      pages.push('...');
      pages.push(total);
    } else if (current >= total - 3) {
      pages.push(1);
      pages.push('...');
      for (let i = total - 4; i <= total; i++) pages.push(i);
    } else {
      pages.push(1);
      pages.push('...');
      for (let i = current - 1; i <= current + 1; i++) pages.push(i);
      pages.push('...');
      pages.push(total);
    }
  }
  return pages;
});

const getCategoryCount = (category: string) => {
  return allProducts.value.filter(p => p.category === category).length;
};

const applyFilters = () => {
  currentPage.value = 1;
};

const clearFilters = () => {
  searchQuery.value = '';
  selectedCategories.value = [];
  selectedRatings.value = [];
  priceMin.value = null;
  priceMax.value = null;
  priceRange.value = 5000;
  inStock.value = false;
  onSale.value = false;
  sortBy.value = 'newest';
  currentPage.value = 1;
};

const fetchProducts = async () => {
  loading.value = true;
  try {
    const response = await api.get('/products');
    allProducts.value = response.data;
  } catch (error) {
    // Fallback data
    allProducts.value = [
      { id: 1, name: 'MacBook Air M2', price: 949, old_price: 1099, category: 'Laptops', rating: 4.5, stock: 15, image: '' },
      { id: 2, name: 'iPhone 15 Pro', price: 1079, old_price: 1199, category: 'Smartphones', rating: 4.8, stock: 8, image: '' },
      { id: 3, name: 'Sony WH-1000XM5', price: 279, old_price: 349, category: 'Headphones', rating: 4.7, stock: 20, image: '' },
      { id: 4, name: 'Apple Watch Series 9', price: 399, old_price: 499, category: 'Smartwatches', rating: 4.6, stock: 12, image: '' },
      { id: 5, name: 'AirPods Pro 2', price: 249, old_price: 299, category: 'Headphones', rating: 4.9, stock: 25, image: '' },
      { id: 6, name: 'Canon EOS R50', price: 599, category: 'Cameras', rating: 4.4, stock: 5, image: '' },
      { id: 7, name: 'JBL Flip 6', price: 129, category: 'Speakers', rating: 4.3, stock: 30, image: '' },
      { id: 8, name: 'ASUS ROG Zephyrus G14', price: 1299, category: 'Laptops', rating: 4.7, stock: 3, image: '' },
    ];
  } finally {
    loading.value = false;
  }
};

// Watch route query for category filter
watch(() => route.query.category, (category) => {
  if (category) {
    const cat = category as string;
    const formatted = cat.charAt(0).toUpperCase() + cat.slice(1);
    if (!selectedCategories.value.includes(formatted)) {
      selectedCategories.value = [formatted];
      applyFilters();
    }
  }
}, { immediate: true });

onMounted(() => {
  fetchProducts();
});
</script>

<style scoped>
.products-page {
  padding: 30px 0 60px;
}

.products-layout {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 40px;
  margin-top: 24px;
}

/* ===== FILTERS SIDEBAR ===== */
.filters-sidebar {
  position: sticky;
  top: 90px;
  align-self: start;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  padding: 24px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.filter-section {
  margin-bottom: 28px;
}

.filter-section h3 {
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #888;
  margin-bottom: 12px;
}

.filter-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.filter-option {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
  color: #ccc;
  transition: color 0.3s ease;
}

.filter-option:hover {
  color: #fff;
}

.filter-option input[type="checkbox"] {
  accent-color: #6c5ce7;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.filter-option .count {
  color: #555;
  font-size: 12px;
  margin-left: auto;
}

.price-range {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.price-inputs {
  display: flex;
  align-items: center;
  gap: 8px;
}

.price-inputs input {
  width: 80px;
  padding: 8px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  color: #fff;
  font-size: 14px;
}

.price-inputs input:focus {
  outline: none;
  border-color: #6c5ce7;
}

.price-inputs span {
  color: #666;
}

.range-slider {
  width: 100%;
  accent-color: #6c5ce7;
  cursor: pointer;
}

.price-labels {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #555;
}

.rating-stars {
  display: flex;
  gap: 2px;
}

.rating-stars .fas {
  color: #555;
}

.rating-stars .fas.filled {
  color: #f1c40f;
}

.btn-clear-filters {
  width: 100%;
  padding: 10px;
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  color: #888;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.btn-clear-filters:hover {
  background: rgba(255, 255, 255, 0.05);
  color: #fff;
}

/* ===== PRODUCTS MAIN ===== */
.products-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 16px;
}

.search-box {
  flex: 1;
  min-width: 200px;
  display: flex;
  align-items: center;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 0 16px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
}

.search-box:focus-within {
  border-color: #6c5ce7;
  background: rgba(108, 92, 231, 0.05);
}

.search-box i {
  color: #666;
}

.search-box input {
  width: 100%;
  padding: 12px 12px;
  background: transparent;
  border: none;
  color: #fff;
  font-size: 15px;
}

.search-box input:focus {
  outline: none;
}

.search-box input::placeholder {
  color: #555;
}

.toolbar-actions {
  display: flex;
  gap: 12px;
  align-items: center;
}

.sort-options select {
  padding: 10px 16px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  color: #ccc;
  font-size: 14px;
  cursor: pointer;
  min-width: 160px;
}

.sort-options select:focus {
  outline: none;
  border-color: #6c5ce7;
}

.view-toggle {
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  color: #ccc;
  cursor: pointer;
  transition: all 0.3s ease;
}

.view-toggle:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
}

.results-stats {
  display: flex;
  justify-content: space-between;
  color: #666;
  font-size: 14px;
  margin-bottom: 20px;
}

/* ===== PRODUCT GRID ===== */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 24px;
}

.product-grid.list-view {
  grid-template-columns: 1fr;
}

.product-grid.list-view .product-card {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 24px;
}

/* ===== LOADING & EMPTY STATES ===== */
.loading-state,
.empty-state {
  text-align: center;
  padding: 80px 20px;
}

.loading-state i,
.empty-state i {
  font-size: 48px;
  color: #6c5ce7;
  margin-bottom: 16px;
}

.loading-state p,
.empty-state p {
  color: #666;
}

.empty-state i {
  opacity: 0.3;
}

/* ===== PAGINATION ===== */
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 40px;
}

.pagination button {
  padding: 8px 14px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  color: #ccc;
  cursor: pointer;
  transition: all 0.3s ease;
}

.pagination button:hover:not(:disabled) {
  background: rgba(108, 92, 231, 0.1);
  border-color: #6c5ce7;
  color: #fff;
}

.pagination button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.page-numbers {
  display: flex;
  gap: 4px;
}

.page-number {
  padding: 8px 14px;
  background: transparent;
  border: none;
  border-radius: 8px;
  color: #888;
  cursor: pointer;
  transition: all 0.3s ease;
}

.page-number:hover {
  color: #fff;
}

.page-number.active {
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  color: #fff;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .products-layout {
    grid-template-columns: 1fr;
  }

  .filters-sidebar {
    position: relative;
    top: 0;
    display: none;
  }

  .filters-sidebar.open {
    display: block;
  }
}

@media (max-width: 768px) {
  .products-toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .toolbar-actions {
    justify-content: space-between;
  }

  .sort-options select {
    width: 100%;
    min-width: auto;
  }

  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 16px;
  }
}

@media (max-width: 480px) {
  .product-grid {
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .price-inputs input {
    width: 60px;
  }
}
</style>