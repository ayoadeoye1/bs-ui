<template>
  <!-- Full-screen split layout -->
  <div class="flex h-screen w-screen overflow-hidden bg-white font-sans">

    <!-- ─── LEFT PANEL ─────────────────────────────────────── -->
    <div class="hidden md:flex flex-col w-[45%] bg-[#fdf6ff] border-r border-[#f0e4ff] p-10 overflow-y-auto">

      <!-- Brand / Logo -->
      <div class="flex items-center gap-3 mb-10">
        <img
          src="../assets/app-logo.png"
          alt="Team Achieve Logo"
          class="h-10 w-auto object-contain"
        />
        <span class="text-[#6d28d9] font-bold text-lg tracking-tight">Team Achieve</span>
      </div>

      <!-- Image card -->
      <div class="flex-1 flex flex-col items-center justify-center">
        <div class="w-full max-w-xs bg-white rounded-2xl shadow-lg overflow-hidden">
          <img
            src="../assets/login-bg.png"
            alt="Happy team celebrating"
            class="w-full h-auto object-cover"
          />
        </div>

        <!-- Caption below the card -->
        <div class="mt-6 text-center">
          <h3 class="text-[#6d28d9] font-bold text-xl mb-1">Team Achieve</h3>
          <p class="text-gray-500 text-sm leading-relaxed">
            Your perfect solution for funding your desires
          </p>
        </div>
      </div>
    </div>

    <!-- ─── RIGHT PANEL ────────────────────────────────────── -->
    <div class="flex-1 flex items-center justify-center px-6 py-12 bg-white overflow-y-auto">
      <div class="w-full max-w-md">

        <!-- Heading -->
        <h2 class="text-3xl font-extrabold text-[#6d28d9] text-center mb-2">
          Welcome Back
        </h2>
        <p class="text-gray-500 text-sm text-center mb-8 leading-relaxed">
          Enter your email address and password to access your account.
        </p>

        <!-- Form -->
        <form @submit.prevent="handleLogin" class="space-y-5">

          <!-- Email -->
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1.5">
              Email Address <span class="text-red-500">*</span>
            </label>
            <input
              v-model="email"
              type="email"
              placeholder="Enter your email"
              required
              class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50 text-gray-900 text-sm outline-none transition focus:border-[#6d28d9] focus:ring-2 focus:ring-purple-100 focus:bg-white placeholder:text-gray-400"
            />
          </div>

          <!-- Password -->
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1.5">
              Password <span class="text-red-500">*</span>
            </label>
            <div class="relative">
              <input
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                placeholder="Enter your password"
                required
                class="w-full px-4 py-3 pr-11 rounded-xl border border-gray-200 bg-gray-50 text-gray-900 text-sm outline-none transition focus:border-[#6d28d9] focus:ring-2 focus:ring-purple-100 focus:bg-white placeholder:text-gray-400"
              />
              <button
                type="button"
                @click="showPassword = !showPassword"
                class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-[#6d28d9] transition-colors p-1"
              >
                <EyeIcon v-if="showPassword" :size="18" />
                <EyeOffIcon v-else :size="18" />
              </button>
            </div>
          </div>

          <!-- Remember me / Forgot password -->
          <div class="flex items-center justify-between text-sm">
            <label class="flex items-center gap-2 cursor-pointer text-gray-500 select-none">
              <input
                type="checkbox"
                v-model="rememberMe"
                class="accent-purple-700 rounded"
              />
              <span>Remember me</span>
            </label>
            <a href="#" class="text-[#6d28d9] font-semibold hover:underline">
              Forgot Password?
            </a>
          </div>

          <!-- Submit -->
          <button
            type="submit"
            :disabled="loading"
            class="w-full py-3.5 rounded-xl bg-[#6d28d9] text-white font-bold text-base tracking-wide transition hover:bg-[#5b21b6] hover:shadow-lg hover:-translate-y-0.5 active:translate-y-0 disabled:opacity-60 disabled:cursor-not-allowed"
          >
            {{ loading ? 'Signing in…' : 'Sign in' }}
          </button>

          <!-- Error message -->
          <p
            v-if="errorMessage"
            class="text-red-500 text-sm text-center mt-2 bg-red-50 border border-red-200 rounded-lg px-4 py-2.5"
          >
            {{ errorMessage }}
          </p>
        </form>

        <!-- Sign up link -->
        <p class="text-center text-sm text-gray-500 mt-6">
          Don't have an account?
          <a href="#" class="text-[#6d28d9] font-bold hover:underline ml-1">Sign up</a>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import api from "@/utils/api";
import { useRouter } from "vue-router";
import { Eye as EyeIcon, EyeOff as EyeOffIcon } from "lucide-vue-next";

const router = useRouter();

const email = ref("");
const password = ref("");
const rememberMe = ref(false);
const showPassword = ref(false);
const loading = ref(false);
const errorMessage = ref("");

const handleLogin = async () => {
  loading.value = true;
  errorMessage.value = "";

  try {
    const response = await api.post("/auth/login", {
      email: email.value,
      password: password.value,
    });

    localStorage.setItem("access_token", response.data.access_token);
    localStorage.setItem("user", JSON.stringify(response.data.user));

    router.push("/dashboard");
  } catch (err) {
    errorMessage.value =
      err.response?.data?.message ||
      "Failed to login. Please check your credentials.";
  } finally {
    loading.value = false;
  }
};
</script>
