<template>
  <footer class="border-t border-slate-200 bg-white">
    <div class="mx-auto flex max-w-6xl flex-col gap-2 px-6 py-6 text-sm text-slate-500 md:flex-row md:items-center md:justify-between">
      <p>&copy; {{ new Date().getFullYear() }} Local Event Hub. All rights reserved.</p>
      <div class="flex gap-4">
        <NuxtLink to="/privacy" class="hover:text-slate-900">Privacy</NuxtLink>
        <NuxtLink to="/terms" class="hover:text-slate-900">Terms</NuxtLink>
        <NuxtLink to="/contact" class="hover:text-slate-900">Contact</NuxtLink>
      </div>
    </div>
  </footer>
</template>

