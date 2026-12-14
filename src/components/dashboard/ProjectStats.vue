<script setup>
import { computed } from 'vue'

const props = defineProps({
  tickets: { type: Array, required: true },
  dueSoonCount: { type: Number, required: true },
  doneCount: { type: Number, required: true },
})

const completionRate = computed(() => props.tickets.length
  ? Math.round((props.doneCount / props.tickets.length) * 100)
  : 0)
</script>

<template>
  <section class="stats-grid">
    <article class="stat-card">
      <span class="stat-icon indigo">▤</span><span class="stat-label">Tickets au total</span>
      <strong>{{ tickets.length }}</strong><small>dans ce projet</small><span class="stat-decoration">▤</span>
    </article>
    <article class="stat-card">
      <span class="stat-icon peach">◷</span><span class="stat-label">À terminer bientôt</span>
      <strong>{{ dueSoonCount }}</strong><small>échéance sous 7 jours</small><span class="stat-decoration">◷</span>
    </article>
    <article class="stat-card">
      <span class="stat-icon mint">✓</span><span class="stat-label">Terminés</span>
      <strong>{{ doneCount }}</strong><small>{{ completionRate }}% des tickets</small><span class="stat-decoration">✓</span>
    </article>
    <article class="stat-card stat-highlight">
      <span class="stat-icon white-icon">✳</span><span class="stat-label">Gardez le rythme</span>
      <strong>Chaque étape<br>compte.</strong><small>Un petit pas à la fois.</small><span class="highlight-orbit">✦</span>
    </article>
  </section>
</template>
