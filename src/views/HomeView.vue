<script setup>
const teamNames = ['Satria', 'Fahri', 'Dimas', 'Hakam', 'Alizha', 'Khansa']

const focusAreas = [
  {
    code: '01',
    title: 'Profil & Identitas Tim',
    description: 'Mengenalkan 6 anggota Kelompok 2 beserta peran, keahlian, dan kontribusi pada setiap karya.',
    to: '/team',
    cta: 'Buka Halaman Tim',
  },
  {
    code: '02',
    title: 'Showcase & Detail Proyek',
    description: 'Menampilkan daftar proyek lengkap dengan pencarian, filter kategori, serta dokumentasi studi kasus.',
    to: '/projects',
    cta: 'Buka Showcase Proyek',
  },
  {
    code: '03',
    title: 'Kontak & Kolaborasi',
    description: 'Saluran komunikasi langsung untuk kolaborasi, pertanyaan teknis, maupun tautan repositori tim.',
    to: '/contact',
    cta: 'Hubungi Tim',
  },
]
</script>

<template>
  <div class="space-y-24 sm:space-y-28 pb-24">
    <!-- 1. Hero Section -->
    <section class="relative pt-28 pb-20 sm:pt-40 sm:pb-24 overflow-hidden">
      <!-- Video Flipped & Gradient Overlay -->
      <div class="absolute inset-0 -z-10 overflow-hidden pointer-events-none">
        <video
          autoplay
          loop
          muted
          playsinline
          class="w-full h-full video-flipped-hero opacity-25 dark:opacity-15"
          poster="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1600&q=80"
        >
          <source src="https://assets.mixkit.co/videos/preview/mixkit-clouds-and-blue-sky-2408-large.mp4" type="video/mp4" />
        </video>
        <div class="absolute inset-0 gradient-overlay-white"></div>
      </div>

      <div class="max-w-[1280px] mx-auto px-6 text-center">
        <!-- Micro Badge -->
        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-surface-subtle dark:bg-[#1E2026] border border-border text-[11px] font-mono text-ink-secondary dark:text-ink-muted mb-8 shadow-subtle">
          <span class="w-1.5 h-1.5 rounded-full bg-ink dark:bg-canvas"></span>
          <span>UI Lanjut &bull; Team Portfolio Kelompok 2</span>
        </div>

        <!-- Headline -->
        <h1 class="text-4xl sm:text-6xl lg:text-7xl font-sans font-medium tracking-tightest text-ink dark:text-canvas leading-[1.08] max-w-4xl mx-auto mb-6">
          Membangun produk digital yang <span class="font-serif italic font-normal text-[1.12em] tracking-normal text-ink dark:text-canvas">terstruktur</span>, terukur, dan bermakna.
        </h1>

        <!-- Subtitle -->
        <p class="text-base sm:text-lg text-ink-muted max-w-2xl mx-auto mb-10 leading-relaxed font-sans font-normal">
          Koleksi karya dan studi kasus pengembangan web serta perancangan antarmuka digital dari Kelompok 2. Berfokus pada interaksi intuitif, estetika fungsional, dan pengalaman pengguna yang nyaman.
        </p>

        <!-- Primary CTA Buttons -->
        <div class="flex flex-wrap items-center justify-center gap-3">
          <router-link
            to="/projects"
            class="btn-multi-layer px-6 py-3 rounded-full text-xs sm:text-sm font-medium inline-flex items-center justify-center"
          >
            Lihat Showcase Proyek
          </router-link>
          <router-link
            to="/team"
            class="px-6 py-3 rounded-full text-xs sm:text-sm font-medium border border-border bg-white/80 dark:bg-[#1A1C21] text-ink dark:text-canvas hover:bg-surface-muted dark:hover:bg-[#22252C] transition-colors"
          >
            Kenali 6 Anggota Tim
          </router-link>
        </div>
      </div>
    </section>

    <!-- 2. Ringkasan Fokus Website -->
    <section class="max-w-[1280px] mx-auto px-6">
      <div class="mb-10">
        <div class="text-xs font-mono text-ink-muted uppercase tracking-wider mb-1">
          Overview Platform
        </div>
        <h2 class="text-2xl sm:text-3xl font-sans font-semibold tracking-tight text-ink dark:text-canvas">
          Struktur Portofolio Kelompok 2
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="item in focusAreas"
          :key="item.code"
          class="p-6 rounded-card border border-border bg-surface dark:bg-[#1A1C21] shadow-subtle flex flex-col justify-between gap-6"
        >
          <div class="space-y-3">
            <div class="text-xs font-mono text-ink-muted">{{ item.code }}</div>
            <h3 class="text-lg font-sans font-semibold text-ink dark:text-canvas">
              {{ item.title }}
            </h3>
            <p class="text-sm text-ink-muted leading-relaxed">
              {{ item.description }}
            </p>
          </div>
          <router-link
            :to="item.to"
            class="text-xs font-mono font-medium text-ink dark:text-canvas hover:underline underline-offset-4 inline-flex items-center gap-1.5"
          >
            <span>{{ item.cta }}</span>
            <span>&rarr;</span>
          </router-link>
        </div>
      </div>
    </section>

    <!-- 3. Anggota Kelompok 2 -->
    <section class="max-w-[1280px] mx-auto px-6">
      <div class="p-8 sm:p-10 rounded-card border border-border bg-surface-subtle dark:bg-[#1A1C21]">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
          <div class="space-y-2 max-w-xl">
            <div class="text-xs font-mono text-ink-muted uppercase tracking-wider">
              Tim Pengembang
            </div>
            <h2 class="text-2xl font-sans font-semibold text-ink dark:text-canvas">
              6 Anggota Kelompok 2
            </h2>
            <p class="text-sm text-ink-muted leading-relaxed">
              Dikembangkan bersama oleh mahasiswa tim Kelompok 2 pada mata kuliah UI Lanjut.
            </p>
          </div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="name in teamNames"
              :key="name"
              class="px-4 py-1.5 rounded-full border border-border bg-white dark:bg-[#22252C] text-xs font-medium text-ink dark:text-canvas"
            >
              {{ name }}
            </span>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
