<template>
  <div class="min-h-screen bg-[#fdf6ff] flex flex-col font-sans">
    <header
      class="md:hidden flex items-center justify-between px-6 py-5 bg-white shadow-sm border-b border-[#f0e4ff]"
    >
      <div class="flex items-center gap-2">
        <div class="bg-[#6d28d9] p-1.5 rounded-lg">
          <LayoutIcon class="text-white" :size="20" />
        </div>
        <span class="text-[#6d28d9] font-bold text-lg">Achieve</span>
      </div>
      <button
        @click="handleLogout"
        class="text-gray-500 hover:text-[#6d28d9] transition-colors"
      >
        <LogOutIcon :size="20" />
      </button>
    </header>

    <main class="flex-1 flex flex-col items-center justify-center px-6 py-12">
      <div
        class="w-full max-w-2xl bg-white p-8 md:p-12 rounded-[2rem] shadow-2xl text-center border border-[#f0e4ff] relative overflow-hidden group"
      >
        <div
          class="absolute -top-12 -right-12 w-48 h-48 bg-purple-50 rounded-full blur-3xl opacity-60 pointer-events-none group-hover:opacity-100 transition-opacity duration-700"
        />
        <div
          class="absolute -bottom-12 -left-12 w-48 h-48 bg-purple-50 rounded-full blur-3xl opacity-60 pointer-events-none group-hover:opacity-100 transition-opacity duration-700"
        />

        <div
          class="w-24 h-24 bg-[#6d28d9] rounded-3xl flex items-center justify-center mx-auto mb-10 shadow-xl shadow-purple-200 transform group-hover:rotate-6 transition-transform duration-500"
        >
          <LayoutIcon class="text-white" :size="48" />
        </div>

        <h1
          class="text-4xl md:text-5xl font-extrabold text-[#6d28d9] mb-6 tracking-tight"
        >
          Dashboard
        </h1>
        <p
          class="text-gray-500 text-lg md:text-xl font-medium mb-12 leading-relaxed max-w-lg mx-auto"
        >
          Welcome to your
          <span class="text-[#6d28d9]">Team Achieve</span> workspace! Your
          journey towards excellence continues today.
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 w-full mb-12">
          <div
            class="bg-gray-50 p-6 rounded-2xl border border-gray-100 text-left hover:bg-white hover:border-[#6d28d9] hover:shadow-lg transition-all cursor-pointer"
          >
            <div
              class="w-10 h-10 bg-white shadow-sm rounded-xl flex items-center justify-center text-[#6d28d9] mb-4"
            >
              <UsersIcon :size="20" />
            </div>
            <h4 class="font-bold text-gray-900 mb-1">Active Projects</h4>
            <p class="text-xs text-gray-500">
              Track your current team progress
            </p>
          </div>
          <div
            class="bg-gray-50 p-6 rounded-2xl border border-gray-100 text-left hover:bg-white hover:border-[#6d28d9] hover:shadow-lg transition-all cursor-pointer"
          >
            <div
              class="w-10 h-10 bg-white shadow-sm rounded-xl flex items-center justify-center text-[#6d28d9] mb-4"
            >
              <TrendingUpIcon :size="20" />
            </div>
            <h4 class="font-bold text-gray-900 mb-1">Performance</h4>
            <p class="text-xs text-gray-500">Analyze your metrics over time</p>
          </div>
        </div>

        <button
          @click="handleLogout"
          class="hidden md:flex w-full py-5 rounded-2xl border-2 border-[#6d28d9] text-[#6d28d9] font-extrabold items-center justify-center gap-2 hover:bg-[#6d28d9] hover:text-white hover:shadow-xl hover:shadow-purple-100 transition-all duration-300"
        >
          <LogOutIcon :size="20" />
          Logout Session
        </button>

        <div class="md:hidden">
          <button
            @click="handleLogout"
            class="w-full py-4 rounded-xl bg-gray-900 text-white font-bold flex items-center justify-center gap-2"
          >
            <LogOutIcon :size="18" />
            Sign Out
          </button>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { useRouter } from "vue-router";
import {
  LayoutDashboard as LayoutIcon,
  LogOut as LogOutIcon,
  Users as UsersIcon,
  TrendingUp as TrendingUpIcon,
} from "lucide-vue-next";

const router = useRouter();

const handleLogout = () => {
  localStorage.removeItem("access_token");
  localStorage.removeItem("user");
  router.push("/login");
};
</script>
