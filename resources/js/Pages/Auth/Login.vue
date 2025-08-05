<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-50 via-white to-gray-100">
    <div class="bg-white/80 backdrop-blur-lg shadow-xl rounded-2xl px-8 py-10 w-full max-w-sm border border-gray-200">
      <img :src="logo" alt="logo" class="h-14 mx-auto mb-6 drop-shadow-sm select-none pointer-events-none">
      <h2 class="text-center text-2xl font-semibold text-gray-800 mb-2 tracking-tight">Selamat Datang</h2>
      <p class="text-center text-gray-500 text-sm mb-8">Silakan login untuk melanjutkan</p>
      <form @submit.prevent="login" class="space-y-5">
        <div>
          <label class="block text-gray-600 text-xs mb-1 font-medium" for="email">Email</label>
          <input v-model="email" id="email" type="email" required autocomplete="username" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:ring-2 focus:ring-blue-100 focus:border-blue-400 outline-none transition text-sm bg-white/70 placeholder-gray-400" placeholder="you@example.com" />
        </div>
        <div>
          <label class="block text-gray-600 text-xs mb-1 font-medium" for="password">Password</label>
          <input v-model="password" id="password" type="password" required autocomplete="current-password" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:ring-2 focus:ring-blue-100 focus:border-blue-400 outline-none transition text-sm bg-white/70 placeholder-gray-400" placeholder="********" />
        </div>
        <button type="submit" @click="loading = true" class="w-full bg-blue-500 hover:bg-blue-600 text-white font-semibold py-2 rounded-lg shadow transition active:scale-95">
          {{ loading ? 'Loading...' : 'Login' }}
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { Inertia } from '@inertiajs/inertia'
import { ref } from 'vue'
import logo from '@/assets/images/logo-arkato.png'

const email = ref('')
const password = ref('')
const loading = ref(false)
function login() {
  Inertia.post('/', {
    email: email.value,
    password: password.value
  })
}
</script>
