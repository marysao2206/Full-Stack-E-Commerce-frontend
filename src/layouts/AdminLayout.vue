<template>
  <div class="admin-layout">
    <!-- Sidebar -->
    <aside class="admin-sidebar" :class="{ collapsed: isCollapsed }">
      <div class="sidebar-header">
        <div class="logo">
          <i class="fas fa-store"></i>
          <span v-if="!isCollapsed">ShopAdmin</span>
        </div>
        <button class="toggle-btn" @click="toggleSidebar">
          <i :class="isCollapsed ? 'fas fa-chevron-right' : 'fas fa-chevron-left'"></i>
        </button>
      </div>

      <nav class="sidebar-nav">
        <router-link to="/admin/dashboard" class="nav-link" :class="{ active: $route.path === '/admin/dashboard' }">
          <i class="fas fa-chart-pie"></i>
          <span v-if="!isCollapsed">Dashboard</span>
        </router-link>

        <router-link to="/admin/categories" class="nav-link" :class="{ active: $route.path.includes('/admin/categories') }">
          <i class="fas fa-tags"></i>
          <span v-if="!isCollapsed">Categories</span>
        </router-link>

        <router-link to="/admin/products" class="nav-link" :class="{ active: $route.path.includes('/admin/products') }">
          <i class="fas fa-box"></i>
          <span v-if="!isCollapsed">Products</span>
        </router-link>

        <router-link to="/admin/orders" class="nav-link" :class="{ active: $route.path.includes('/admin/orders') }">
          <i class="fas fa-shopping-bag"></i>
          <span v-if="!isCollapsed">Orders</span>
          <span v-if="!isCollapsed" class="badge">{{ pendingOrders }}</span>
        </router-link>

        <router-link to="/admin/users" class="nav-link" :class="{ active: $route.path.includes('/admin/users') }">
          <i class="fas fa-users"></i>
          <span v-if="!isCollapsed">Users</span>
        </router-link>

        <router-link to="/admin/reviews" class="nav-link" :class="{ active: $route.path.includes('/admin/reviews') }">
          <i class="fas fa-star"></i>
          <span v-if="!isCollapsed">Reviews</span>
        </router-link>

        <router-link to="/admin/settings" class="nav-link" :class="{ active: $route.path.includes('/admin/settings') }">
          <i class="fas fa-cog"></i>
          <span v-if="!isCollapsed">Settings</span>
        </router-link>

        <div class="nav-divider"></div>

        <a href="#" class="nav-link logout" @click.prevent="handleLogout">
          <i class="fas fa-sign-out-alt"></i>
          <span v-if="!isCollapsed">Logout</span>
        </a>
      </nav>

      <div class="sidebar-footer" v-if="!isCollapsed">
        <div class="admin-info">
          <div class="admin-avatar">A</div>
          <div>
            <p class="admin-name">Admin</p>
            <p class="admin-email">admin@shopiyo.com</p>
          </div>
        </div>
      </div>
    </aside>

    <!-- Main Content -->
    <div class="admin-main" :class="{ expanded: isCollapsed }">
      <!-- Top Bar -->
      <header class="admin-header">
        <div class="header-left">
          <h1>{{ pageTitle }}</h1>
          <p class="breadcrumb">{{ breadcrumb }}</p>
        </div>
        <div class="header-right">
          <button class="icon-btn" @click="toggleNotifications">
            <i class="fas fa-bell"></i>
            <span v-if="notifications > 0" class="notification-dot">{{ notifications }}</span>
          </button>
          <button class="icon-btn" @click="toggleTheme">
            <i :class="isDark ? 'fas fa-sun' : 'fas fa-moon'"></i>
          </button>
          <div class="admin-profile" @click="toggleProfileMenu">
            <img src="/admin-avatar.png" alt="Admin" />
            <span>Admin</span>
            <i class="fas fa-chevron-down"></i>
          </div>
        </div>
      </header>

      <!-- Page Content -->
      <main class="admin-content">
        <router-view />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();
const isCollapsed = ref(false);
const isDark = ref(true);
const notifications = ref(5);
const pendingOrders = ref(12);

const pageTitle = computed(() => {
  const path = router.currentRoute.value.path;
  const titles: Record<string, string> = {
    '/admin/dashboard': 'Dashboard',
    '/admin/categories': 'Categories',
    '/admin/products': 'Products',
    '/admin/orders': 'Orders',
    '/admin/users': 'Users',
    '/admin/reviews': 'Reviews',
    '/admin/settings': 'Settings',
  };
  return titles[path] || 'Dashboard';
});

const breadcrumb = computed(() => {
  const path = router.currentRoute.value.path;
  return path.split('/').filter(Boolean).join(' / ');
});

const toggleSidebar = () => {
  isCollapsed.value = !isCollapsed.value;
};

const toggleTheme = () => {
  isDark.value = !isDark.value;
  document.documentElement.classList.toggle('light-mode');
};

const toggleNotifications = () => {
  notifications.value = 0;
};

const toggleProfileMenu = () => {
  // Toggle profile dropdown
};

const handleLogout = () => {
  localStorage.removeItem('token');
  localStorage.removeItem('admin');
  router.push('/admin/login');
};

// Load saved state
onMounted(() => {
  const saved = localStorage.getItem('admin_sidebar_collapsed');
  if (saved) {
    isCollapsed.value = JSON.parse(saved);
  }
});
</script>

<style scoped>
.admin-layout {
  display: flex;
  min-height: 100vh;
  background: #0a0a0f;
  color: #e0e0e0;
}

/* ===== SIDEBAR ===== */
.admin-sidebar {
  width: 260px;
  min-height: 100vh;
  background: #0f0f1a;
  border-right: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  transition: width 0.3s ease;
  z-index: 1000;
  overflow: hidden;
}

.admin-sidebar.collapsed {
  width: 72px;
}

.admin-sidebar.collapsed .logo span,
.admin-sidebar.collapsed .nav-link span,
.admin-sidebar.collapsed .badge,
.admin-sidebar.collapsed .sidebar-footer {
  display: none;
}

.admin-sidebar.collapsed .nav-link {
  justify-content: center;
}

.admin-sidebar.collapsed .nav-link i {
  margin-right: 0;
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 20px;
  font-weight: 800;
  color: #fff;
}

.logo i {
  font-size: 24px;
  color: #6c5ce7;
}

.toggle-btn {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.05);
  color: #888;
  width: 32px;
  height: 32px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.toggle-btn:hover {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

.sidebar-nav {
  flex: 1;
  padding: 16px 12px;
  overflow-y: auto;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 14px;
  border-radius: 10px;
  color: #888;
  text-decoration: none;
  transition: all 0.3s ease;
  margin-bottom: 2px;
  position: relative;
}

.nav-link i {
  width: 20px;
  text-align: center;
  font-size: 16px;
}

.nav-link:hover {
  background: rgba(255, 255, 255, 0.03);
  color: #fff;
}

.nav-link.active {
  background: rgba(108, 92, 231, 0.1);
  color: #a29bfe;
}

.nav-link.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 24px;
  background: #6c5ce7;
  border-radius: 0 4px 4px 0;
}

.nav-link .badge {
  margin-left: auto;
  background: #e74c3c;
  color: #fff;
  font-size: 11px;
  padding: 1px 8px;
  border-radius: 50px;
}

.nav-link.logout {
  color: #e74c3c;
}

.nav-link.logout:hover {
  background: rgba(231, 76, 60, 0.1);
}

.nav-divider {
  height: 1px;
  background: rgba(255, 255, 255, 0.05);
  margin: 16px 0;
}

/* ===== SIDEBAR FOOTER ===== */
.sidebar-footer {
  padding: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.admin-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.admin-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: #fff;
}

.admin-name {
  font-size: 14px;
  font-weight: 600;
}

.admin-email {
  font-size: 12px;
  color: #666;
}

/* ===== MAIN CONTENT ===== */
.admin-main {
  flex: 1;
  margin-left: 260px;
  transition: margin-left 0.3s ease;
}

.admin-main.expanded {
  margin-left: 72px;
}

/* ===== HEADER ===== */
.admin-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 32px;
  background: rgba(15, 15, 26, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-left h1 {
  font-size: 22px;
  font-weight: 700;
}

.breadcrumb {
  font-size: 13px;
  color: #666;
  text-transform: capitalize;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.icon-btn {
  position: relative;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.05);
  color: #888;
  cursor: pointer;
  transition: all 0.3s ease;
}

.icon-btn:hover {
  background: rgba(108, 92, 231, 0.1);
  color: #fff;
}

.notification-dot {
  position: absolute;
  top: -2px;
  right: -2px;
  width: 18px;
  height: 18px;
  background: #e74c3c;
  color: #fff;
  font-size: 10px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.admin-profile {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 12px 6px 6px;
  border-radius: 50px;
  background: rgba(255, 255, 255, 0.03);
  cursor: pointer;
  transition: all 0.3s ease;
}

.admin-profile:hover {
  background: rgba(255, 255, 255, 0.05);
}

.admin-profile img {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  object-fit: cover;
}

.admin-profile span {
  font-size: 14px;
  font-weight: 500;
}

.admin-profile i {
  font-size: 12px;
  color: #666;
}

/* ===== CONTENT ===== */
.admin-content {
  padding: 24px 32px;
  min-height: calc(100vh - 80px);
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .admin-sidebar {
    width: 72px;
  }

  .admin-sidebar .logo span,
  .admin-sidebar .nav-link span,
  .admin-sidebar .badge,
  .admin-sidebar .sidebar-footer {
    display: none;
  }

  .admin-sidebar .nav-link {
    justify-content: center;
  }

  .admin-sidebar .nav-link i {
    margin-right: 0;
  }

  .admin-main {
    margin-left: 72px;
  }

  .admin-header {
    padding: 12px 16px;
    flex-wrap: wrap;
    gap: 12px;
  }

  .admin-content {
    padding: 16px;
  }

  .header-left h1 {
    font-size: 18px;
  }
}
</style>