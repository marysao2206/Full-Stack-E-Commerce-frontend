<template>
  <div class="auth-page">
    <div class="container">
      <div class="auth-container">
        <div class="auth-card">
          <div class="auth-header">
            <h1>Welcome Back</h1>
            <p>Sign in to your Shopiyo account</p>
          </div>

          <div v-if="error" class="alert alert-error">
            <i class="fas fa-exclamation-circle"></i> {{ error }}
          </div>

          <form @submit.prevent="handleLogin">
            <div class="form-group">
              <label>Email Address</label>
              <input
                type="email"
                v-model="form.email"
                placeholder="user@user.com"
                required
              />
            </div>

            <div class="form-group">
              <label>Password</label>
              <div class="password-input">
                <input
                  :type="showPassword ? 'text' : 'password'"
                  v-model="form.password"
                  placeholder="Enter your password"
                  required
                />
                <button type="button" @click="showPassword = !showPassword">
                  <i :class="showPassword ? 'fas fa-eye-slash' : 'fas fa-eye'"></i>
                </button>
              </div>
            </div>

            <div class="form-options">
              <label class="remember-me">
                <input type="checkbox" v-model="form.remember" />
                Remember me
              </label>
              <router-link to="/forgot-password" class="forgot-link">
                Forgot password?
              </router-link>
            </div>

            <button type="submit" class="btn-primary btn-auth" :disabled="loading">
              <span v-if="loading"><i class="fas fa-spinner fa-spin"></i> Signing in...</span>
              <span v-else><i class="fas fa-sign-in-alt"></i> Sign In</span>
            </button>
          </form>

          <div class="auth-footer">
            <p>Don't have an account? <router-link to="/register">Register</router-link></p>
          </div>

          <div class="demo-credentials">
            <p>Demo credentials:</p>
            <code>user@user.com / password</code>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import api from '@/axios';

const router = useRouter();
const route = useRoute();

const form = reactive({
  email: 'user@user.com',
  password: '',
  remember: false,
});

const loading = ref(false);
const error = ref('');
const showPassword = ref(false);

const handleLogin = async () => {
  error.value = '';
  loading.value = true;

  try {
    const response = await api.post('/login', {
      email: form.email,
      password: form.password,
    });

    const { token, user } = response.data;
    localStorage.setItem('token', token);
    localStorage.setItem('user', JSON.stringify(user));
    api.defaults.headers.common['Authorization'] = `Bearer ${token}`;

    const redirect = route.query.redirect || '/';
    router.push(redirect as string);
  } catch (err: any) {
    if (err.response?.data?.message) {
      error.value = err.response.data.message;
    } else {
      error.value = 'Invalid email or password. Please try again.';
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.auth-page {
  min-height: calc(100vh - 200px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 0;
}

.auth-container {
  width: 100%;
  max-width: 440px;
}

.auth-card {
  background: rgba(255, 255, 255, 0.02);
  border-radius: 24px;
  padding: 40px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.auth-header {
  text-align: center;
  margin-bottom: 32px;
}

.auth-header h1 {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 4px;
}

.auth-header p {
  color: #888;
}

.alert {
  padding: 12px 16px;
  border-radius: 8px;
  font-size: 14px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.alert-error {
  background: rgba(231, 76, 60, 0.1);
  border: 1px solid rgba(231, 76, 60, 0.15);
  color: #e74c3c;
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

.password-input {
  position: relative;
}

.password-input input {
  padding-right: 48px;
}

.password-input button {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: transparent;
  border: none;
  color: #555;
  cursor: pointer;
}

.password-input button:hover {
  color: #fff;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 16px 0 24px;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #888;
  cursor: pointer;
}

.remember-me input[type="checkbox"] {
  accent-color: #6c5ce7;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.forgot-link {
  font-size: 14px;
  color: #a29bfe;
  transition: color 0.3s ease;
}

.forgot-link:hover {
  color: #fff;
}

.btn-auth {
  width: 100%;
  justify-content: center;
  padding: 14px;
}

.auth-footer {
  text-align: center;
  margin-top: 20px;
  color: #888;
  font-size: 14px;
}

.auth-footer a {
  color: #a29bfe;
  font-weight: 600;
  transition: color 0.3s ease;
}

.auth-footer a:hover {
  color: #fff;
}

.demo-credentials {
  margin-top: 20px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 8px;
  border: 1px dashed rgba(255, 255, 255, 0.06);
  text-align: center;
}

.demo-credentials p {
  font-size: 13px;
  color: #555;
  margin-bottom: 4px;
}

.demo-credentials code {
  color: #a29bfe;
  font-size: 14px;
  background: rgba(108, 92, 231, 0.1);
  padding: 4px 12px;
  border-radius: 4px;
}

@media (max-width: 480px) {
  .auth-card {
    padding: 24px;
  }

  .auth-header h1 {
    font-size: 24px;
  }

  .form-options {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}
</style>