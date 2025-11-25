<template>
  <section class="space-y-6">
    <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <p class="text-sm uppercase tracking-[0.3em] text-slate-500">Browse</p>
        <h1 class="text-3xl font-bold">Upcoming events near you</h1>
      </div>
      <NuxtLink
        to="/create"
        class="rounded-full bg-slate-900 px-4 py-2 text-sm font-semibold text-white"
      >
        Host your own
      </NuxtLink>
    </div>

    <div class="grid gap-4 md:grid-cols-2">
      <article
        v-for="n in 4"
        :key="n"
        class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm"
      >
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-slate-500">
          {{ new Date().toLocaleDateString() }}
        </p>
        <h2 class="mt-2 text-xl font-semibold">Sample event #{{ n }}</h2>
        <p class="mt-1 text-sm text-slate-600">San Diego, CA · 75 attendees</p>
        <NuxtLink
          :to="`/events/${n}`"
          class="mt-4 inline-flex items-center text-sm font-semibold text-slate-900"
        >
          View details →
        </NuxtLink>
      </article>
    </div>
  </section>
</template>
