<script setup>
defineProps({
  modal: { type: String, default: '' },
  projectForm: { type: Object, required: true },
  ticketForm: { type: Object, required: true },
  memberForm: { type: Object, required: true },
  profileForm: { type: Object, required: true },
  statuses: { type: Array, required: true },
  activeProject: { type: Object, default: null },
  selectedTicket: { type: Object, default: null },
  user: { type: Object, default: null },
})

defineEmits(['close', 'create-project', 'save-ticket', 'invite-member', 'save-profile', 'delete-ticket', 'logout', 'delete-project'])
</script>

<template>
  <div v-if="modal" class="modal-backdrop" @click.self="$emit('close')">
    <form v-if="modal === 'project'" class="modal-card" @submit.prevent="$emit('create-project')">
      <button type="button" class="modal-close" @click="$emit('close')">×</button><span class="eyebrow">NOUVEL ESPACE DE TRAVAIL</span><h2>Créer un projet</h2><p class="muted">Donnez un nom et un objectif à votre espace.</p>
      <label>Nom du projet<input v-model="projectForm.name" required maxlength="120" placeholder="Ex. Refonte du site web"></label>
      <label>Description<textarea v-model="projectForm.description" required rows="3" placeholder="Quel est l’objectif de ce projet ?"></textarea></label>
      <div class="modal-actions"><button type="button" class="button outline" @click="$emit('close')">Annuler</button><button class="button primary">Créer le projet <span>→</span></button></div>
    </form>

    <form v-else-if="modal === 'ticket'" class="modal-card modal-wide" @submit.prevent="$emit('save-ticket')">
      <button type="button" class="modal-close" @click="$emit('close')">×</button><span class="eyebrow">{{ ticketForm._id ? 'MODIFIER LE TICKET' : 'NOUVEAU TICKET' }}</span><h2>{{ ticketForm._id ? 'Mettre à jour le ticket' : 'Créer un ticket' }}</h2>
      <label>Titre<input v-model="ticketForm.title" required maxlength="160" placeholder="Ex. Préparer les maquettes"></label>
      <label>Description<textarea v-model="ticketForm.description" required rows="4" placeholder="Décrivez le travail à réaliser…"></textarea></label>
      <div class="form-row"><label>Statut<select v-model="ticketForm.status"><option v-for="status in statuses" :key="status">{{ status }}</option></select></label><label>Date d’estimation<input v-model="ticketForm.estimate_date" required type="date" :min="new Date().toISOString().slice(0, 10)"></label></div>
      <div class="assignee-picker"><span class="assignee-label">Personnes assignées</span><div v-if="activeProject?.member_details?.length" class="assignee-options"><label v-for="member in activeProject.member_details" :key="member._id" class="assignee-option"><input v-model="ticketForm.assignee_ids" type="checkbox" :value="member._id"><span>{{ member.prenom }} {{ member.nom }}</span><small>{{ member.role === 'owner' ? 'Propriétaire' : member.role === 'admin' ? 'Administrateur' : 'Équipe' }}</small></label></div><p v-else class="muted">Aucun membre n’est encore disponible pour l’assignation.</p></div>
      <p v-if="ticketForm._id && selectedTicket && String(selectedTicket.creator_id) === String(user?._id)" class="delete-line"><button type="button" class="danger-link" @click="$emit('delete-ticket', selectedTicket)">Supprimer ce ticket</button></p>
      <div class="modal-actions"><button type="button" class="button outline" @click="$emit('close')">Annuler</button><button class="button primary">{{ ticketForm._id ? 'Enregistrer' : 'Créer le ticket' }} <span>→</span></button></div>
    </form>

    <form v-else-if="modal === 'members'" class="modal-card" @submit.prevent="$emit('invite-member')">
      <button type="button" class="modal-close" @click="$emit('close')">×</button><span class="eyebrow">COLLABORATION</span><h2>Inviter un membre</h2><p class="muted">La personne doit déjà avoir créé un compte.</p>
      <label>Email du membre<input v-model="memberForm.email" required type="email" placeholder="collegue@exemple.com"></label><label>Rôle<select v-model="memberForm.role"><option value="team">Équipe</option><option value="admin">Administrateur</option></select></label>
      <div class="modal-actions"><button type="button" class="button outline" @click="$emit('close')">Fermer</button><button class="button primary">Ajouter au projet <span>→</span></button></div>
    </form>

    <form v-else-if="modal === 'profile'" class="modal-card" @submit.prevent="$emit('save-profile')">
      <button type="button" class="modal-close" @click="$emit('close')">×</button><span class="eyebrow">VOTRE COMPTE</span><h2>Modifier le profil</h2>
      <div class="form-row"><label>Prénom<input v-model="profileForm.prenom" required></label><label>Nom<input v-model="profileForm.nom" required></label></div><label>Téléphone<input v-model="profileForm.telephone" required></label><label>Adresse email<input v-model="profileForm.email" required type="email"></label>
      <div class="modal-actions"><button type="button" class="button outline" @click="$emit('close')">Annuler</button><button class="button primary">Enregistrer</button></div><button type="button" class="danger-link" @click="$emit('logout'); $emit('close')">Se déconnecter</button>
    </form>

    <div v-else-if="modal === 'project-settings'" class="modal-card">
      <button type="button" class="modal-close" @click="$emit('close')">×</button><span class="eyebrow">PARAMÈTRES</span><h2>{{ activeProject?.name }}</h2><p class="muted">Statut : {{ activeProject?.status }}</p>
      <div class="modal-actions"><button type="button" class="button outline" @click="$emit('close')">Fermer</button><button type="button" class="button danger-button" @click="$emit('delete-project')">Supprimer le projet</button></div>
    </div>
  </div>
</template>
