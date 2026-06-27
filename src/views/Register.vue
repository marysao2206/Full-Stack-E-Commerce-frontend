<template>
  <div class="auth-page">
    <div class="container">
      <div class="auth-container">
        <div class="auth-card">
          <div class="auth-header">
            <h1>Create Account</h1>
            <p>Join Shopiyo and start shopping</p>
          </div>

          <div v-if="error" class="alert alert-error">
            <i class="fas fa-exclamation-circle"></i> {{ error }}
          </div>

          <form @submit.prevent="handleRegister">
            <div class="form-row">
              <div class="form-group">
                <label>First Name</label>
                <input type="text" v-model="form.firstName" placeholder="John" required />
              </div>
              <div class="form-group">
                <label>Last Name</label>
                <input type="text" v-model="form.lastName" placeholder="Doe" required />
              </div>
            </div>

            <div class="form-group">
              <label>Email Address</label>
              <input type="email" v-model="form.email" placeholder="user@user.com" required />
            </div>

            <div class="form-group">
              <label>Password</label>
              <div class="password-input">
                <input
                  :type="showPassword ? 'text' : 'password'"
                  v-model="form.password"
                  placeholder="Min 8 characters"
                  required
                  minlength="8"
                />
                <button type="button" @click="showPassword = !showPassword">
                  <i :class="showPassword ? 'fas fa-eye-slash' : 'fas fa-eye'"></i>
                </button>
              </div>
            </div>

            <div class="form-group">
              <label>Confirm Password</label>
              <input
                :type="showPassword ? 'text' : 'password'"
                v-model="form.passwordConfirmation"
                placeholder="Confirm your password"
                required
              />
            </div>

            <div class="form-group">
              <label class="terms">
                <input type="checkbox" v-model="form.agreeTerms" required />
                I agree to the <router-link to="/terms">Terms of Service</router-link> and
                <router-link to="/privacy">Privacy Policy</router-link>
              </label>
            </div>

            <button type="submit" class="btn-primary btn-auth" :disabled="loading">
              <span v-if="loading"><i class="fas fa-spinner fa-spin"></i> Creating account...</span>
              <span v-else><i class="fas fa-user-plus"></i> Create Account</span>
            </button>
          </form>

          <div class="auth-footer">
            <p>Already have an account? <router-link to="/login">Sign In</router-link></p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';
import { useRouter } from 'vue-router';
import api from '@/axios';

const router = useRouter();

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  password: '',
  passwordConfirmation: '',
  agreeTerms: false,
});

const loading = ref(false);
const error = ref('');
const showPassword = ref(false);

const handleRegister = async () => {
  error.value = '';

  if (form.password !== form.passwordConfirmation) {
    error.value = 'Passwords do not match.';
    return;
  }

  if (form.password.length < 8) {
    error.value = 'Password must be at least 8 characters.';
    return;
  }

  loading.value = true;

  try {
    await api.post('/register', {
      first_name: form.firstName,
      last_name: form.lastName,
      email: form.email,
      password: form.password,
      password_confirmation: form.passwordConfirmation,
    });

    router.push('/login?registered=true');
  } catch (err: any) {
    if (err.response?.data?.errors) {
      const errors = err.response.data.errors;
      error.value = Object.values(errors).flat()[0] || 'Registration failed.';
    } else if (err.response?.data?.message) {
      error.value = err.response.data.message;
    } else {
      error.value = 'Registration failed. Please try again.';
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
/* Same styles as Login.vue, plus: */
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.terms {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 14px;
  color: #888;
  cursor: pointer;
}

.terms input[type="checkbox"] {
  margin-top: 2px;
  accent-color: #6c5ce7;
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

.terms a {
  color: #a29bfe;
  transition: color 0.3s ease;
}

.terms a:hover {
  color: #fff;
}

@media (max-width: 480px) {
  .form-row {
    grid-template-columns: 1fr;
  }
}
</style>