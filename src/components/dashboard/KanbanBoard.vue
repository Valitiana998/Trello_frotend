<script setup>
const props = defineProps({
  statuses: { type: Array, required: true },
  tickets: { type: Array, required: true },
  visibleTickets: { type: Array, required: true },
  filter: { type: String, required: true },
  activeProject: { type: Object, default: null },
  initials: { type: String, default: 'U' },
})

const emit = defineEmits(['update:filter', 'create-ticket', 'show-ticket', 'edit-ticket', 'drop-ticket'])

function dueLabel(date) {
  if (!date) return 'Sans échéance'
  return new Intl.DateTimeFormat('fr-FR', { day: 'numeric', month: 'short' }).format(new Date(`${String(date).slice(0, 10)}T12:00:00`))
}

function startDragging(event, ticket) {
  event.dataTransfer.setData('ticket-id', String(ticket._id))
}
</script>

<template>
  <section class="board-section">
    <div class="board-heading">
      <div><h2>Tableau des tickets <span class="count-pill">{{ tickets.length }}</span></h2><p>Organisez le travail et gardez un œil sur l’avancement.</p></div>
      <div class="board-tools">
        <div class="filter-wrap"><span>☷</span><select :value="filter" @change="emit('update:filter', $event.target.value)"><option>Tous</option><option v-for="status in statuses" :key="status">{{ status }}</option></select></div>
        <button class="icon-button view-toggle" title="Vue tableau">▦</button>
        <div class="avatar-stack compact"><span class="avatar avatar-small">{{ initials }}</span><span class="avatar avatar-small avatar-alt">{{ activeProject?.name?.slice(0, 1) }}</span></div>
      </div>
    </div>
    <div class="kanban-board">
      <section v-for="(status, colIndex) in statuses" :key="status" class="kanban-column" @dragover.prevent @drop="emit('drop-ticket', $event, status)">
        <header class="column-heading">
          <div class="column-title"><span class="status-dot" :class="`status-${colIndex}`"></span><h3>{{ status }}</h3><span class="column-count">{{ visibleTickets.filter((ticket) => ticket.status === status).length }}</span></div>
          <button class="column-add" :title="`Créer dans ${status}`" @click="emit('create-ticket', null, status)">＋</button>
        </header>
        <div class="ticket-list">
          <article v-for="ticket in visibleTickets.filter((item) => item.status === status)" :key="ticket._id" class="ticket-card" draggable="true" @dragstart="startDragging($event, ticket)" @click="emit('show-ticket', ticket)">
            <div class="ticket-topline"><span class="ticket-type"><span class="type-square" :class="`type-${colIndex}`">▰</span> TICKET</span><button class="ticket-menu" @click.stop="emit('edit-ticket', ticket)">···</button></div>
            <h4>{{ ticket.title }}</h4><p class="ticket-description">{{ ticket.description }}</p>
            <div class="ticket-meta">
              <span class="due-date" :class="{ overdue: ticket.estimate_date && new Date(ticket.estimate_date) < new Date() && ticket.status !== 'Terminé' }"><span>◷</span> {{ dueLabel(ticket.estimate_date) }}</span>
              <span class="ticket-comments">☷ 0</span>
              <div class="avatar-stack ticket-avatars"><span v-for="(assignee, index) in (ticket.assignee_ids || []).slice(0, 2)" :key="assignee" class="avatar avatar-tiny" :class="`avatar-color-${index}`">{{ String(assignee).slice(0, 2).toUpperCase() }}</span><span v-if="!ticket.assignee_ids?.length" class="unassigned">＋</span></div>
            </div>
          </article>
          <button v-if="!visibleTickets.some((ticket) => ticket.status === status)" class="empty-column" @click="emit('create-ticket', null, status)"><span>＋</span><small>Ajouter un ticket</small></button>
        </div>
        <button class="add-ticket-row" @click="emit('create-ticket', null, status)"><span>＋</span> Ajouter un ticket</button>
      </section>
    </div>
  </section>
</template>
