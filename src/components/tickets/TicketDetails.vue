<script setup>
defineProps({
  selectedTicket: { type: Object, required: true },
  activeProject: { type: Object, default: null },
  statuses: { type: Array, required: true },
  comments: { type: Array, required: true },
  user: { type: Object, default: null },
  initials: { type: String, default: 'U' },
  commentText: { type: String, default: '' },
})

defineEmits(['close', 'change-status', 'delete-comment', 'add-comment', 'update:commentText'])

function dueLabel(date) {
  if (!date) return 'Sans échéance'
  return new Intl.DateTimeFormat('fr-FR', { day: 'numeric', month: 'short' }).format(new Date(`${String(date).slice(0, 10)}T12:00:00`))
}
</script>

<template>
  <aside class="detail-backdrop" @click.self="$emit('close')">
    <section class="detail-panel">
      <header class="detail-header"><span class="ticket-type"><span class="type-square type-1">▰</span> TICKET · {{ activeProject?.name }}</span><button class="modal-close" @click="$emit('close')">×</button></header>
      <div class="detail-content">
        <span class="eyebrow">{{ selectedTicket.status }}</span><h2>{{ selectedTicket.title }}</h2><p class="detail-description">{{ selectedTicket.description }}</p>
        <div class="detail-properties"><div><span>Échéance</span><strong>◷ {{ dueLabel(selectedTicket.estimate_date) }}</strong></div><div><span>Statut</span><select :value="selectedTicket.status" @change="$emit('change-status', selectedTicket, $event.target.value)"><option v-for="status in statuses" :key="status">{{ status }}</option></select></div></div>
        <div class="detail-divider"></div><h3>Commentaires <span class="count-pill">{{ comments.length }}</span></h3>
        <div class="comment-list">
          <article v-for="comment in comments" :key="comment._id" class="comment">
            <span class="avatar avatar-small">{{ comment.author?.prenom?.[0] || 'U' }}{{ comment.author?.nom?.[0] || '' }}</span>
            <div class="comment-body"><div class="comment-author"><strong>{{ comment.author ? `${comment.author.prenom} ${comment.author.nom}` : 'Utilisateur' }}</strong><small>{{ comment.created_at ? new Date(comment.created_at).toLocaleDateString('fr-FR') : 'À l’instant' }}</small><button v-if="String(comment.author_id) === String(user?._id)" class="comment-delete" @click="$emit('delete-comment', comment)">×</button></div><p>{{ comment.body }}</p></div>
          </article>
          <p v-if="!comments.length" class="muted">Aucun commentaire pour le moment.</p>
        </div>
        <form class="comment-form" @submit.prevent="$emit('add-comment')"><span class="avatar avatar-small">{{ initials }}</span><div><textarea :value="commentText" rows="3" placeholder="Écrire un commentaire…" @input="$emit('update:commentText', $event.target.value)"></textarea><button class="button primary small-button">Commenter <span>→</span></button></div></form>
      </div>
    </section>
  </aside>
</template>
