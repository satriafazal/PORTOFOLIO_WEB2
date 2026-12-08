<script setup>
import BaseBadge from '@/components/common/BaseBadge.vue'

defineProps({
  member: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="bg-surface dark:bg-[#181A20] rounded-card border border-border/40 p-6 sm:p-7 shadow-card hover:shadow-card-hover hover:border-ink/20 dark:hover:border-white/20 transition-all duration-200 flex flex-col h-full text-left">
    
    <!-- Top: Avatar -->
    <div class="mb-5">
      <router-link
        :to="`/team/${member.id}`"
        class="w-16 h-16 rounded-full overflow-hidden border border-border shadow-subtle bg-surface-muted block focus:outline-none group/avatar cursor-pointer"
        title="Buka Profil Anggota"
      >
        <img
          :src="member.avatar"
          :alt="member.name"
          class="w-full h-full object-cover group-hover/avatar:scale-105 transition-transform"
        />
      </router-link>
    </div>

    <!-- Name & Role -->
    <h3 class="font-sans font-semibold text-lg text-ink dark:text-canvas mb-1">
      <router-link
        :to="`/team/${member.id}`"
        class="hover:underline focus:outline-none"
      >
        {{ member.name }}
      </router-link>
    </h3>
    <p class="text-xs font-sans text-ink-secondary dark:text-ink-muted mb-3">
      {{ member.role }}
    </p>

    <!-- Bio -->
    <p class="text-xs text-ink-muted line-clamp-2 leading-relaxed mb-5 flex-grow font-sans">
      {{ member.bio }}
    </p>

    <!-- Skills Badges -->
    <div class="flex flex-wrap gap-1.5 mb-5">
      <BaseBadge
        v-for="skill in member.skills.slice(0, 3)"
        :key="skill"
        variant="neutral"
      >
        {{ skill }}
      </BaseBadge>
      <span v-if="member.skills.length > 3" class="text-[10px] font-sans text-ink-muted self-center">
        +{{ member.skills.length - 3 }}
      </span>
    </div>

    <!-- Action Link & Social Links -->
    <div class="pt-4 border-t border-border/20 flex items-center justify-between">
      <router-link
        :to="`/team/${member.id}`"
        class="text-xs font-medium text-ink dark:text-canvas hover:underline inline-flex items-center gap-1.5 focus:outline-none font-sans"
      >
        <span>Lihat Profil</span>
        <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7" />
        </svg>
      </router-link>

      <div class="flex items-center gap-3 text-ink-muted text-xs font-sans">
        <a :href="member.github" target="_blank" rel="noopener noreferrer" class="hover:text-ink dark:hover:text-canvas transition focus:outline-none">GH</a>
        <span>/</span>
        <a :href="member.linkedin" target="_blank" rel="noopener noreferrer" class="hover:text-ink dark:hover:text-canvas transition focus:outline-none">LI</a>
      </div>
    </div>

  </div>
</template>
