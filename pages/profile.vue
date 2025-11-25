<template>
  <section class="space-y-6">
    <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <p class="text-sm uppercase tracking-[0.3em] text-slate-500">Organizer profile</p>
        <h1 class="text-3xl font-bold">Your public presence</h1>
      </div>
      <button class="rounded-full border border-slate-300 px-4 py-2 text-sm font-semibold text-slate-700">
        Edit profile
      </button>
    </div>

    <div class="grid gap-6 md:grid-cols-2">
      <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
        <h2 class="text-lg font-semibold">Profile summary</h2>
        <p class="mt-2 text-sm text-slate-600">
          Showcase your organization and keep members updated with the latest announcements.
        </p>
      </article>
      <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
        <h2 class="text-lg font-semibold">Upcoming events</h2>
        <p class="mt-2 text-sm text-slate-600">
          Draft or publish new events to keep your audience engaged year-round.
        </p>
      </article>
    </div>
  </section>
</template>
