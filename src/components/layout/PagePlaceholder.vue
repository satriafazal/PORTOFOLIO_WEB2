<script setup>
defineProps({
  badge: {
    type: String,
    default: 'Kerangka Halaman',
  },
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <div class="max-w-[1280px] mx-auto px-6 py-20 sm:py-28">
    <div class="max-w-2xl space-y-5">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-surface-subtle dark:bg-[#1E2026] border border-border text-[11px] font-mono text-ink-muted uppercase tracking-wider">
        <span class="w-1.5 h-1.5 rounded-full bg-ink dark:bg-canvas"></span>
        <span>{{ badge }}</span>
      </div>

      <h1 class="text-3xl sm:text-4xl font-sans font-medium tracking-tightest text-ink dark:text-canvas">
        {{ title }}
      </h1>

      <p class="text-sm sm:text-base text-ink-muted leading-relaxed font-sans">
        {{ description }}
      </p>

      <div class="pt-2 flex flex-wrap items-center gap-3">
        <router-link
          to="/"
          class="btn-multi-layer px-5 py-2.5 rounded-full text-xs sm:text-sm font-medium inline-flex items-center justify-center"
        >
          Kembali ke Overview
        </router-link>
        <router-link
          to="/projects"
          class="px-5 py-2.5 rounded-full text-xs sm:text-sm font-medium border border-border text-ink dark:text-canvas hover:bg-surface-muted dark:hover:bg-[#1E2026] transition-colors"
        >
          Lihat Showcase Proyek
        </router-link>
      </div>
    </div>
  </div>
</template>
