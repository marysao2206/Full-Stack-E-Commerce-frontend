<template>
  <div class="profile-page">
    <div class="container">
      <Breadcrumb :items="['Home', 'Profile']" />

      <div class="page-header">
        <h1>My Profile</h1>
      </div>

      <div class="profile-grid">
        <!-- Sidebar -->
        <aside class="profile-sidebar">
          <div class="profile-avatar">
            <div class="avatar-placeholder">
              {{ userInitials }}
            </div>
            <h3>{{ user.name }}</h3>
            <p>{{ user.email }}</p>
          </div>

          <nav class="profile-nav">
            <router-link to="/profile" class="nav-link active">
              <i class="fas fa-user"></i> Personal Info
            </router-link>
            <router-link to="/orders" class="nav-link">
              <i class="fas fa-box"></i> Orders
            </router-link>
            <router-link to="/wishlist" class="nav-link">
              <i class="fas fa-heart"></i> Wishlist
            </router-link>
            <router-link to="/profile/addresses" class="nav-link">
              <i class="fas fa-map-marker-alt"></i> Addresses
            </router-link>
            <router-link to="/profile/settings" class="nav-link">
              <i class="fas fa-cog"></i> Settings
            </router-link>
            <a href="#" class="nav-link logout" @click.prevent="handleLogout">
              <i class="fas fa-sign-out-alt"></i> Logout
            </a>
          </nav>
        </aside>

        <!-- Main Content -->
        <div class="profile-content">
          <div class="profile-card">
            <h2>Personal Information</h2>

            <form @submit.prevent="updateProfile">
              <div class="form-row">
                <div class="form-group">
                  <label>First Name</label>
                  <input type="text" v-model="profile.firstName" required />
                </div>
                <div class="form-group">
                  <label>Last Name</label>
                  <input type="text" v-model="profile.lastName" required />
                </div>
              </div>

              <div class="form-group">
                <label>Email Address</label>
                <input type="email" v-model="profile.email" required />
              </div>

              <div class="form-group">
                <label>Phone Number</label>
                <input type="tel" v-model="profile.phone" />
              </div>

              <button type="submit" class="btn-primary" :disabled="saving">
                <span v-if="saving"><i class="fas fa-spinner fa-spin"></i> Saving...</span>
                <span v-else><i class="fas fa-save"></i> Save Changes</span>
              </button>
            </form>
          </div>

          <div class="profile-card">
            <h2>Recent Orders</h2>
            <div v-if="recentOrders.length > 0" class="recent-orders">
              <div v-for="order in recentOrders" :key="order.id" class="recent-order">
                <div class="order-info">
                  <span class="order-id">#{{ order.id }}</span>
                  <span class="order-date">{{ formatDate(order.date) }}</span>
                  <span :class="['order-status', order.status.toLowerCase()]">
                    {{ order.status }}
                  </span>
                </div>
                <div class="order-amount">
                  ${{ order.total.toFixed(2) }}
                </div>
              </div>
            </div>
            <p v-else class="no-orders">No recent orders</p>
            <router-link to="/orders" class="view-all">View All Orders →</router-link>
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
const saving = ref(false);
const user = ref({ name: 'User', email: 'user@user.com' });
const profile = ref({
  firstName: 'User',
  lastName: '',
  email: 'user@user.com',
  phone: '',
});
const recentOrders = ref([]);

const userInitials = computed(() => {
  const name = user.value.name || 'User';
  return name.split(' ').map(n => n[0]).join('').toUpperCase();
});

const fetchProfile = async () => {
  try {
    const response = await api.get('/user');
    user.value = response.data;
    const [firstName, ...lastNameParts] = response.data.name.split(' ');
    profile.value = {
      firstName: firstName || '',
      lastName: lastNameParts.join(' ') || '',
      email: response.data.email,
      phone: response.data.phone || '',
    };
  } catch (error) {
    // Fallback
    user.value = { name: 'User', email: 'user@user.com' };
    profile.value = { firstName: 'User', lastName: '', email: 'user@user.com', phone: '' };
  }
};

const fetchRecentOrders = async () => {
  try {
    const response = await api.get('/orders/recent');
    recentOrders.value = response.data;
  } catch (error) {
    recentOrders.value = [
      { id: 1001, date: '2024-01-15', status: 'Delivered', total: 1228 },
      { id: 1002, date: '2024-01-10', status: 'Processing', total: 399 },
    ];
  }
};

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
};

const updateProfile = async () => {
  saving.value = true;
  try {
    await api.put('/user', profile.value);
    alert('Profile updated successfully!');
  } catch (error) {
    alert('Failed to update profile.');
  } finally {
    saving.value = false;
  }
};

const handleLogout = () => {
  localStorage.removeItem('token');
  localStorage.removeItem('user');
  delete api.defaults.headers.common['Authorization'];
  router.push('/login');
};

onMounted(() => {
  fetchProfile();
  fetchRecentOrders();
});
</script>

<style scoped>
.profile-page {
  padding: 30px 0 60px;
}

.page-header {
  margin: 24px 0 32px;
}

.page-header h1 {
  font-size: 32px;
  font-weight: 700;
}

.profile-grid {
  display: grid;
  grid-template-columns: 260px 1fr;
  gap: 40px;
}

/* ===== SIDEBAR ===== */
.profile-sidebar {
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  padding: 24px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  position: sticky;
  top: 90px;
  align-self: start;
}

.profile-avatar {
  text-align: center;
  padding-bottom: 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  margin-bottom: 20px;
}

.avatar-placeholder {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  font-weight: 700;
  color: #fff;
  margin: 0 auto 12px;
}

.profile-avatar h3 {
  font-size: 18px;
  font-weight: 600;
}

.profile-avatar p {
  font-size: 14px;
  color: #666;
}

.profile-nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.profile-nav .nav-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 14px;
  border-radius: 8px;
  color: #888;
  transition: all 0.3s ease;
  text-decoration: none;
}

.profile-nav .nav-link:hover {
  background: rgba(255, 255, 255, 0.03);
  color: #fff;
}

.profile-nav .nav-link.active {
  background: rgba(108, 92, 231, 0.1);
  color: #a29bfe;
}

.profile-nav .nav-link.logout {
  color: #e74c3c;
  margin-top: 8px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  padding-top: 16px;
}

.profile-nav .nav-link.logout:hover {
  background: rgba(231, 76, 60, 0.1);
}

/* ===== CONTENT ===== */
.profile-content {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.profile-card {
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  padding: 24px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.profile-card h2 {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 20px;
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

.form-group input {
  width: 100%;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  color: #fff;
  font-size: 15px;
}

.form-group input:focus {
  outline: none;
  border-color: #6c5ce7;
  background: rgba(108, 92, 231, 0.05);
}

/* ===== RECENT ORDERS ===== */
.recent-order {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.03);
}

.recent-order:last-child {
  border-bottom: none;
}

.order-info {
  display: flex;
  align-items: center;
  gap: 16px;
}

.order-id {
  font-weight: 600;
}

.order-date {
  font-size: 14px;
  color: #666;
}

.order-status {
  padding: 2px 12px;
  border-radius: 50px;
  font-size: 12px;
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

.order-amount {
  font-weight: 600;
  color: #6c5ce7;
}

.no-orders {
  color: #666;
  padding: 12px 0;
}

.view-all {
  display: inline-block;
  margin-top: 12px;
  color: #a29bfe;
  font-weight: 600;
  transition: color 0.3s ease;
}

.view-all:hover {
  color: #fff;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .profile-grid {
    grid-template-columns: 1fr;
  }

  .profile-sidebar {
    position: relative;
    top: 0;
  }
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .order-info {
    flex-wrap: wrap;
  }
}
</style>