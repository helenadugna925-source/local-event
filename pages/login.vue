<template>
  <section class="mx-auto max-w-md space-y-8">
    <div>
      <p class="text-sm font-semibold uppercase tracking-[0.3em] text-slate-500">Account</p>
      <h1 class="mt-2 text-3xl font-bold">Welcome back</h1>
      <p class="mt-2 text-sm text-slate-500">Log in to manage your events and RSVPs.</p>
    </div>

    <form class="space-y-4 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
      <label class="block text-sm font-medium text-slate-700">
        Email address
        <input
          type="email"
          placeholder="you@example.com"
          class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
        />
      </label>

      <label class="block text-sm font-medium text-slate-700">
        Password
        <input
          type="password"
          placeholder="••••••••"
          class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-slate-500 focus:outline-none focus:ring-2 focus:ring-slate-200"
        />
      </label>

      <button
        type="button"
        class="w-full rounded-lg bg-slate-900 px-4 py-2 text-sm font-semibold text-white"
      >
        Sign in
      </button>
    </form>
  </section>
</template>
