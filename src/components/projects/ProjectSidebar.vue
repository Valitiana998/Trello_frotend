<script setup>
defineProps({
  projects: { type: Array, required: true },
  activeProjectId: { type: [String, Number], default: '' },
  user: { type: Object, default: null },
  initials: { type: String, default: 'U' },
})

defineEmits(['select-project', 'create-project', 'open-profile', 'logout'])
</script>

<template>
  <aside class="sidebar">
    <a class="brand" href="#" @click.prevent="$emit('select-project', activeProjectId)"><span class="brand-mark">✳</span> Trello<span class="brand-dot">.</span></a>
    <div class="workspace-label">ESPACE DE TRAVAIL <button class="tiny-add" title="Créer un projet" @click="$emit('create-project')">＋</button></div>
    <nav class="project-nav">
      <button
        v-for="(project, index) in projects"
        :key="project._id"
        class="project-link"
        :class="{ selected: String(project._id) === String(activeProjectId) }"
        @click="$emit('select-project', project._id)"
      >
        <span class="project-icon" :class="`color-${index % 5}`">{{ project.name?.slice(0, 1)?.toUpperCase() }}</span>
        <span class="project-name">{{ project.name }}</span>
        <span v-if="String(project._id) === String(activeProjectId)" class="nav-chevron">⌄</span>
      </button>
      <div v-if="!projects.length" class="empty-nav">Vos projets apparaîtront ici.</div>
    </nav>
    <button class="create-project-link" @click="$emit('create-project')"><span>＋</span> Créer un projet</button>
    <div class="sidebar-bottom">
      <div class="upgrade-card"><span class="upgrade-spark">✦</span><strong>Un projet, une équipe.</strong><p>Gardez vos idées et vos tâches au même endroit.</p><span class="upgrade-art">↗</span></div>
      <button class="profile-button" @click="$emit('open-profile')">
        <span class="avatar">{{ initials }}</span>
        <span class="profile-text"><strong>{{ user?.prenom }} {{ user?.nom }}</strong><small>Mon compte</small></span>
        <span class="profile-menu" @click.stop="$emit('logout')">↗</span>
      </button>
    </div>
  </aside>
</template>
