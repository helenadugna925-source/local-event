<template>
  <section class="space-y-8">
    <div class="rounded-2xl bg-gradient-to-r from-slate-900 to-slate-700 px-10 py-16 text-white">
      <p class="text-sm uppercase tracking-[0.3em] text-slate-300">Discover events nearby</p>
      <h1 class="mt-4 text-4xl font-bold leading-tight md:text-5xl">
        Find and create local events in seconds.
      </h1>
      <p class="mt-4 max-w-2xl text-lg text-slate-200">
        Local Event Hub helps your community publish meetups, workshops, and festivals with a clean,
        mobile-friendly interface.
      </p>
      <div class="mt-8 flex flex-col gap-4 sm:flex-row">
        <NuxtLink
          to="/events"
          class="rounded-full bg-white px-6 py-3 text-center font-semibold text-slate-900"
        >
          Browse events
        </NuxtLink>
        <NuxtLink
          to="/create"
          class="rounded-full border border-white/50 px-6 py-3 text-center font-semibold text-white"
        >
          Host an event
        </NuxtLink>
      </div>
    </div>

    <div class="grid gap-6 md:grid-cols-2">
      <article class="rounded-2xl border border-slate-200 bg-white p-6">
        <h2 class="text-xl font-semibold">For organizers</h2>
        <p class="mt-2 text-sm text-slate-600">
          Collect RSVPs, manage attendee lists, and publish updates without juggling spreadsheets.
        </p>
      </article>
      <article class="rounded-2xl border border-slate-200 bg-white p-6">
        <h2 class="text-xl font-semibold">For attendees</h2>
        <p class="mt-2 text-sm text-slate-600">
          Follow communities you care about and get automatic reminders before an event starts.
        </p>
      </article>
    </div>
  </section>
</template>
