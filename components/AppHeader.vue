<template>
  <header class="bg-white shadow-sm">
    <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
      <NuxtLink to="/" class="text-xl font-semibold text-slate-900">
        Local Event Hub
      </NuxtLink>

      <div class="hidden items-center gap-6 text-sm font-medium text-slate-600 md:flex">
        <NuxtLink to="/events" class="hover:text-slate-900">Events</NuxtLink>
        <NuxtLink to="/create" class="hover:text-slate-900">Create Event</NuxtLink>
        <NuxtLink to="/profile" class="hover:text-slate-900">Profile</NuxtLink>
      </div>

      <div class="flex items-center gap-3">
        <NuxtLink to="/login" class="text-sm font-semibold text-slate-700 hover:text-slate-900">
          Log in
        </NuxtLink>
        <NuxtLink
          to="/signup"
          class="rounded-full bg-slate-900 px-4 py-2 text-sm font-semibold text-white"
        >
          Sign up
        </NuxtLink>
      </div>
    </nav>
  </header>
</template>

