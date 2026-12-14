<script setup>
defineProps({ darkMode: { type: Boolean, default: false } })
defineEmits(['toggle'])
</script>

<template>
  <button
    class="theme-toggle"
    type="button"
    :aria-label="darkMode ? 'Passer en mode clair' : 'Passer en mode sombre'"
    :title="darkMode ? 'Passer en mode clair' : 'Passer en mode sombre'"
    @click="$emit('toggle')"
  >
    <span aria-hidden="true">{{ darkMode ? '☀' : '☾' }}</span>
    {{ darkMode ? 'Mode clair' : 'Mode sombre' }}
  </button>
</template>
