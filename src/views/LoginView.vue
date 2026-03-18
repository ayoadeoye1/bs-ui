<template>
  <div class="flex h-screen w-screen overflow-hidden bg-white font-sans">
    <div
      class="hidden md:flex flex-col md:w-1/2 bg-[#fdf6ff] border-r border-[#f0e4ff] p-12 overflow-y-auto"
    >
      <div class="flex items-center gap-3 mb-10">
        <img
          src="../assets/app-logo.png"
          alt="Team Achieve Logo"
          class="h-10 w-auto object-contain"
        />
      </div>

      <div class="flex-1 flex flex-col items-center justify-center">
        <div
          class="w-full max-w-sm bg-white rounded-3xl shadow-2xl overflow-hidden transform hover:scale-[1.02] transition-transform duration-500"
        >
          <img
            src="../assets/login-bg.png"
            alt="Happy team celebrating"
            class="w-full h-auto object-cover"
          />
        </div>

        <div class="mt-8 text-center max-w-sm">
          <h3 class="text-[#6d28d9] font-extrabold text-2xl mb-2">
            Team Achieve
          </h3>
          <p class="text-gray-500 text-base leading-relaxed">
            Your perfect solution for funding your desires
          </p>
        </div>
      </div>
    </div>

    <div
      class="flex-1 md:w-1/2 flex items-center justify-center px-8 py-12 bg-white overflow-y-auto"
    >
      <div class="w-full max-w-md">
        <div class="md:hidden flex flex-col items-center mb-10">
          <img
            src="../assets/app-logo.png"
            alt="Team Achieve Logo"
            class="h-12 w-auto object-contain mb-3"
          />
        </div>

        <h2
          class="text-3xl font-extrabold text-[#6d28d9] text-center md:text-left mb-2"
        >
          Welcome Back
        </h2>
        <p
          class="text-gray-500 text-sm text-center md:text-left mb-10 leading-relaxed"
        >
          Enter your email address and password to access your account.
        </p>

        <form @submit.prevent="handleLogin" class="space-y-6">
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-2">
              Email Address <span class="text-red-500">*</span>
            </label>
            <input
              v-model="email"
              type="email"
              placeholder="Enter your email"
              required
              class="w-full px-5 py-3.5 rounded-2xl border border-gray-200 bg-gray-50 text-gray-900 text-sm outline-none transition focus:border-[#6d28d9] focus:ring-4 focus:ring-purple-50 focus:bg-white placeholder:text-gray-400"
            />
          </div>

          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-2">
              Password <span class="text-red-500">*</span>
            </label>
            <div class="relative">
              <input
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                placeholder="Enter your password"
                required
                class="w-full px-5 py-3.5 pr-12 rounded-2xl border border-gray-200 bg-gray-50 text-gray-900 text-sm outline-none transition focus:border-[#6d28d9] focus:ring-4 focus:ring-purple-50 focus:bg-white placeholder:text-gray-400"
              />
              <button
                type="button"
                @click="showPassword = !showPassword"
                class="absolute right-4 top-1/2 -translate-y-1/2 text-gray-400 hover:text-[#6d28d9] transition-colors p-1"
              >
                <EyeIcon v-if="showPassword" :size="20" />
                <EyeOffIcon v-else :size="20" />
              </button>
            </div>
          </div>

          <div class="flex items-center justify-between text-sm">
            <label
              class="flex items-center gap-2.5 cursor-pointer text-gray-500 select-none group"
            >
              <input
                type="checkbox"
                v-model="rememberMe"
                class="w-4 h-4 text-[#6d28d9] border-gray-300 rounded focus:ring-[#6d28d9] cursor-pointer"
              />
              <span class="group-hover:text-gray-700 transition-colors"
                >Remember me</span
              >
            </label>
            <a
              href="#"
              class="text-[#6d28d9] font-bold hover:underline underline-offset-4"
            >
              Forgot Password?
            </a>
          </div>

          <button
            type="submit"
            :disabled="loading"
            class="w-full py-4 rounded-2xl bg-[#6d28d9] text-white font-extrabold text-base tracking-wide transition-all shadow-lg shadow-purple-200 hover:bg-[#5b21b6] hover:shadow-purple-300 hover:-translate-y-0.5 active:translate-y-0 disabled:opacity-60 disabled:cursor-not-allowed"
          >
            {{ loading ? "Signing in…" : "Sign in" }}
          </button>

          <p
            v-if="errorMessage"
            class="text-red-600 text-sm text-center mt-3 bg-red-50 border border-red-100 rounded-xl px-4 py-3 animate-pulse"
          >
            {{ errorMessage }}
          </p>
        </form>

        <p class="text-center text-sm text-gray-500 mt-8">
          Don't have an account?
          <a
            href="#"
            class="text-[#6d28d9] font-extrabold hover:underline underline-offset-4 ml-1"
            >Sign up</a
          >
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
