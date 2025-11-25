<template>
  <section class="space-y-8">
    <div class="text-center">
      <p class="text-sm font-semibold uppercase tracking-[0.3em] text-slate-500">Organizer tools</p>
      <h1 class="mt-2 text-3xl font-bold">Publish a new event</h1>
      <p class="mt-2 text-sm text-slate-600">
        Share all the essential details so attendees know when, where, and why to show up.
      </p>
    </div>

    <form class="space-y-6 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
      <label class="block text-sm font-medium text-slate-700">
        Event name
        <input
          type="text"
          placeholder="Community design meetup"
          class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
        />
      </label>

      <div class="grid gap-4 md:grid-cols-2">
        <label class="block text-sm font-medium text-slate-700">
          Date
          <input
            type="date"
            class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
          />
        </label>
        <label class="block text-sm font-medium text-slate-700">
          Time
          <input
            type="time"
            class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
          />
        </label>
      </div>

      <label class="block text-sm font-medium text-slate-700">
        Location
        <input
          type="text"
          placeholder="123 Market St, San Diego"
          class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
        />
      </label>

      <label class="block text-sm font-medium text-slate-700">
        Description
        <textarea
          rows="4"
          placeholder="Tell attendees what to expect..."
          class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
        ></textarea>
      </label>

      <button
        type="button"
        class="w-full rounded-lg bg-slate-900 px-4 py-2 text-sm font-semibold text-white"
      >
        Save draft
      </button>
    </form>
  </section>
</template>
