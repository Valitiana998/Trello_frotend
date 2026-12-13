<script setup>
import { computed, onMounted, reactive, ref } from 'vue'

const configuredApi = import.meta.env.VITE_API_URL
const API = (configuredApi && !/^https?:\/\/(localhost|127\.0\.0\.1)(:\d+)?(?:\/|$)/i.test(configuredApi)
  ? configuredApi
  : `http://${window.location.hostname || '127.0.0.1'}:8000/api`).replace(/\/$/, '')
const darkMode = ref(localStorage.getItem('trello_theme') === 'dark')
const token = ref(localStorage.getItem('trello_token') || '')
const user = ref(JSON.parse(localStorage.getItem('trello_user') || 'null'))
const projects = ref([])
const activeProjectId = ref('')
const tickets = ref([])
const comments = ref([])
const selectedTicket = ref(null)
const busy = ref(false)
const error = ref('')
const toast = ref('')
const authMode = ref('login')
const resetToken = ref('')
const modal = ref('')
const search = ref('')
const filter = ref('Tous')
const authForm = reactive({ nom: '', prenom: '', telephone: '', email: '', password: '', password_confirmation: '' })
const projectForm = reactive({ name: '', description: '' })
const ticketForm = reactive({ _id: '', title: '', description: '', status: 'À faire', estimate_date: '', assignee_ids: [] })
const memberForm = reactive({ email: '', role: 'team' })
const profileForm = reactive({ nom: '', prenom: '', telephone: '', email: '' })
const commentText = ref('')
const statuses = ['À faire', 'En cours', 'En validation', 'Terminé']
const showAuth = computed(() => !token.value)
const activeProject = computed(() => projects.value.find((project) => String(project._id) === String(activeProjectId.value)))
const visibleTickets = computed(() => tickets.value.filter((ticket) => {
  const matchesSearch = `${ticket.title} ${ticket.description}`.toLowerCase().includes(search.value.toLowerCase())
  return matchesSearch && (filter.value === 'Tous' || ticket.status === filter.value)
}))
const doneCount = computed(() => tickets.value.filter((ticket) => ticket.status === 'Terminé').length)
const dueSoonCount = computed(() => tickets.value.filter((ticket) => ticket.estimate_date && new Date(ticket.estimate_date) <= new Date(Date.now() + 7 * 86400000) && ticket.status !== 'Terminé').length)
const initials = computed(() => `${user.value?.prenom?.[0] || ''}${user.value?.nom?.[0] || ''}`.toUpperCase() || 'U')

function toggleTheme() {
  darkMode.value = !darkMode.value
  localStorage.setItem('trello_theme', darkMode.value ? 'dark' : 'light')
}

async function api(path, options = {}) {
  const requestUrl = `${API}${path}`
  const requestPath = new URL(requestUrl, window.location.href).pathname
  window.history.replaceState({ ...window.history.state, apiPath: requestPath }, '', `${requestPath}${window.location.search}`)
  const response = await fetch(requestUrl, {
    ...options,
    headers: { Accept: 'application/json', 'Content-Type': 'application/json', ...(token.value ? { Authorization: `Bearer ${token.value}` } : {}), ...options.headers },
    body: options.body ? JSON.stringify(options.body) : undefined,
  })
  const payload = response.status === 204 ? null : await response.json().catch(() => ({}))
  if (!response.ok) {
    if (response.status === 401 && token.value && !['/login', '/register'].includes(path)) {
      token.value = ''
      user.value = null
      projects.value = []
      activeProjectId.value = ''
      tickets.value = []
      comments.value = []
      selectedTicket.value = null
      localStorage.removeItem('trello_token')
      localStorage.removeItem('trello_user')
      throw new Error('Votre session n’est plus valide. Connectez-vous à nouveau.')
    }
    const validation = payload?.errors ? Object.values(payload.errors).flat()[0] : null
    throw new Error(validation || payload?.message || 'Une erreur est survenue. Vérifiez le serveur API.')
  }
  return payload
}

function notify(message) {
  toast.value = message
  setTimeout(() => { toast.value = '' }, 2800)
}

function normalizeProject(project) {
  const id = project?._id ?? project?.id
  return { ...project, _id: id == null ? '' : String(id) }
}

async function authenticate() {
  error.value = ''
  busy.value = true
  try {
    if (authMode.value === 'forgot') {
      await api('/forgot-password', { method: 'POST', body: { email: authForm.email } })
      notify('Lien envoyé si cette adresse existe.')
      return
    }
    if (authMode.value === 'reset') {
      await api('/reset-password', { method: 'POST', body: { email: authForm.email, token: resetToken.value, password: authForm.password, password_confirmation: authForm.password_confirmation } })
      authMode.value = 'login'
      authForm.password = ''
      authForm.password_confirmation = ''
      notify('Mot de passe réinitialisé. Connectez-vous.')
      return
    }
    const register = authMode.value === 'register'
    const result = await api(register ? '/register' : '/login', { method: 'POST', body: register ? authForm : { email: authForm.email, password: authForm.password } })
    token.value = result.token
    user.value = result.user
    localStorage.setItem('trello_token', result.token)
    localStorage.setItem('trello_user', JSON.stringify(result.user))
    await loadProjects()
  } catch (exception) { error.value = exception.message }
  finally { busy.value = false }
}

function logout() {
  api('/logout', { method: 'POST' }).catch(() => {})
  token.value = ''
  user.value = null
  projects.value = []
  tickets.value = []
  localStorage.removeItem('trello_token')
  localStorage.removeItem('trello_user')
}

async function loadProjects() {
  try {
    const result = await api('/projects')
    projects.value = Array.isArray(result) ? result.map(normalizeProject) : []
    if (projects.value.some((project) => !project._id)) {
      throw new Error('Le serveur n’a pas retourné l’identifiant d’un projet.')
    }
    if (!projects.value.some((project) => project._id === String(activeProjectId.value))) activeProjectId.value = projects.value.length ? projects.value[0]._id : ''
    await loadTickets()
  } catch (exception) { error.value = exception.message }
}

async function loadTickets() {
  if (!activeProjectId.value || ['undefined', 'null'].includes(activeProjectId.value)) { tickets.value = []; return }
  try { tickets.value = await api(`/projects/${activeProjectId.value}/tickets`) }
  catch (exception) { error.value = exception.message }
}

async function selectProject(id) {
  if (id == null || ['', 'undefined', 'null'].includes(String(id))) {
    activeProjectId.value = ''
    tickets.value = []
    return
  }
  activeProjectId.value = String(id)
  selectedTicket.value = null
  await loadTickets()
}

function openProjectModal() {
  projectForm.name = ''
  projectForm.description = ''
  modal.value = 'project'
}

async function createProject() {
  try {
    const project = normalizeProject(await api('/projects', { method: 'POST', body: projectForm }))
    if (!project._id) throw new Error('Le serveur n’a pas retourné l’identifiant du projet créé.')
    projects.value.unshift(project)
    activeProjectId.value = project._id
    modal.value = ''
    await loadTickets()
    notify('Projet créé avec succès.')
  } catch (exception) { error.value = exception.message }
}

function openTicketModal(ticket = null, status = 'À faire') {
  if (!ticket && !activeProjectId.value) {
    error.value = 'Créez ou sélectionnez un projet avant de créer un ticket.'
    return
  }
  selectedTicket.value = null
  Object.assign(ticketForm, ticket ? { _id: ticket._id, title: ticket.title, description: ticket.description, status: ticket.status, estimate_date: String(ticket.estimate_date || '').slice(0, 10), assignee_ids: ticket.assignee_ids || [] } : { _id: '', title: '', description: '', status, estimate_date: '', assignee_ids: [] })
  modal.value = 'ticket'
}

async function saveTicket() {
  if (!ticketForm._id && !activeProjectId.value) {
    error.value = 'Créez ou sélectionnez un projet avant de créer un ticket.'
    modal.value = ''
    return
  }
  try {
    const payload = { title: ticketForm.title, description: ticketForm.description, status: ticketForm.status, estimate_date: ticketForm.estimate_date, assignee_ids: ticketForm.assignee_ids }
    const result = ticketForm._id ? await api(`/tickets/${ticketForm._id}`, { method: 'PUT', body: payload }) : await api(`/projects/${activeProjectId.value}/tickets`, { method: 'POST', body: payload })
    const index = tickets.value.findIndex((ticket) => String(ticket._id) === String(result._id))
    if (index >= 0) tickets.value[index] = result
    else tickets.value.unshift(result)
    modal.value = ''
    notify(ticketForm._id ? 'Ticket mis à jour.' : 'Ticket créé.')
  } catch (exception) { error.value = exception.message }
}

async function changeStatus(ticket, status) {
  try {
    const updated = await api(`/tickets/${ticket._id}`, { method: 'PUT', body: { status } })
    const index = tickets.value.findIndex((item) => String(item._id) === String(ticket._id))
    if (index >= 0) tickets.value[index] = updated
    if (selectedTicket.value && String(selectedTicket.value._id) === String(ticket._id)) selectedTicket.value = updated
  } catch (exception) { error.value = exception.message; await loadTickets() }
}

async function deleteTicket(ticket) {
  if (!confirm(`Supprimer « ${ticket.title} » ?`)) return
  try {
    await api(`/tickets/${ticket._id}`, { method: 'DELETE' })
    tickets.value = tickets.value.filter((item) => String(item._id) !== String(ticket._id))
    selectedTicket.value = null
    modal.value = ''
    notify('Ticket supprimé.')
  } catch (exception) { error.value = exception.message }
}

async function showTicket(ticket) {
  selectedTicket.value = ticket
  comments.value = []
  try { comments.value = await api(`/tickets/${ticket._id}/comments`) }
  catch (exception) { error.value = exception.message }
}

async function addComment() {
  if (!commentText.value.trim()) return
  try {
    comments.value.push(await api(`/tickets/${selectedTicket.value._id}/comments`, { method: 'POST', body: { body: commentText.value.trim() } }))
    commentText.value = ''
  } catch (exception) { error.value = exception.message }
}

async function deleteComment(comment) {
  if (!confirm('Supprimer ce commentaire ?')) return
  try {
    await api(`/comments/${comment._id}`, { method: 'DELETE' })
    comments.value = comments.value.filter((item) => String(item._id) !== String(comment._id))
  } catch (exception) { error.value = exception.message }
}

async function inviteMember() {
  try {
    await api(`/projects/${activeProjectId.value}/members`, { method: 'POST', body: memberForm })
    memberForm.email = ''
    modal.value = ''
    notify('Membre ajouté au projet.')
    await loadProjects()
  } catch (exception) { error.value = exception.message }
}

function openProfileModal() {
  Object.assign(profileForm, { nom: user.value?.nom || '', prenom: user.value?.prenom || '', telephone: user.value?.telephone || '', email: user.value?.email || '' })
  modal.value = 'profile'
}

async function saveProfile() {
  try {
    user.value = await api('/profile', { method: 'PUT', body: profileForm })
    localStorage.setItem('trello_user', JSON.stringify(user.value))
    modal.value = ''
    notify('Profil mis à jour.')
  } catch (exception) { error.value = exception.message }
}

async function deleteProject() {
  if (!confirm('Supprimer ce projet et ses tickets ?')) return
  try {
    await api(`/projects/${activeProjectId.value}`, { method: 'DELETE' })
    projects.value = projects.value.filter((project) => String(project._id) !== String(activeProjectId.value))
    activeProjectId.value = projects.value.length ? String(projects.value[0]._id) : ''
    modal.value = ''
    await loadTickets()
  } catch (exception) { error.value = exception.message }
}

function dueLabel(date) {
  if (!date) return 'Sans échéance'
  return new Intl.DateTimeFormat('fr-FR', { day: 'numeric', month: 'short' }).format(new Date(`${String(date).slice(0, 10)}T12:00:00`))
}
function onDrop(event, status) {
  const ticket = tickets.value.find((item) => String(item._id) === event.dataTransfer.getData('ticket-id'))
  if (ticket && ticket.status !== status) changeStatus(ticket, status)
}

onMounted(async () => {
  const query = new URLSearchParams(window.location.search)
  if (query.has('reset_token')) {
    resetToken.value = query.get('reset_token') || ''
    authForm.email = query.get('email') || ''
    authMode.value = 'reset'
  }
  if (token.value) await loadProjects()
})
</script>

<template>
  <main v-if="showAuth" class="auth-layout" :class="{ 'theme-dark': darkMode }">
    <section class="auth-aside"><a class="brand brand-light" href="#"><span class="brand-mark">✳</span> Trello<span class="brand-dot">.</span></a><div class="auth-message"><span class="eyebrow">VOTRE ESPACE DE TRAVAIL</span><h1>Les grandes idées<br>avancent <em>ensemble.</em></h1><p>Organisez les projets, suivez les tickets et faites avancer votre équipe, simplement.</p><div class="auth-art"><div class="art-card"><span class="art-tag">EN COURS</span><strong>Refonte de l’expérience</strong><div class="art-progress"><i></i></div><div class="art-people"><b>AL</b><b>MD</b><b>+2</b></div></div><div class="art-check">✓</div><div class="art-spark">✦</div></div></div><small>© 2026 Trello. Travaillez mieux, ensemble.</small></section>
    <section class="auth-main"><div class="auth-top">Pas encore de compte ? <button class="text-button" @click="authMode = authMode === 'register' ? 'login' : 'register'">{{ authMode === 'register' ? 'Se connecter' : 'Créer un compte' }}</button></div><form class="auth-card" @submit.prevent="authenticate"><div class="auth-icon">✳</div><span class="eyebrow">{{ authMode === 'register' ? 'REJOIGNEZ VOTRE ÉQUIPE' : authMode === 'forgot' || authMode === 'reset' ? 'RÉCUPÉRATION DE COMPTE' : 'CONTENT DE VOUS REVOIR' }}</span><h2>{{ authMode === 'register' ? 'Créer un compte' : authMode === 'forgot' ? 'Mot de passe oublié ?' : authMode === 'reset' ? 'Choisir un nouveau mot de passe' : 'Bienvenue à nouveau' }}</h2><p class="muted">{{ authMode === 'forgot' ? 'Saisissez votre email pour recevoir un lien.' : authMode === 'reset' ? 'Choisissez un nouveau mot de passe pour votre compte.' : 'Connectez-vous pour retrouver vos projets.' }}</p><div v-if="authMode === 'register'" class="form-row"><label>Prénom<input v-model="authForm.prenom" required autocomplete="given-name" placeholder="Ex. Aina"></label><label>Nom<input v-model="authForm.nom" required autocomplete="family-name" placeholder="Ex. Rakoto"></label></div><label v-if="authMode === 'register'">Téléphone<input v-model="authForm.telephone" required autocomplete="tel" placeholder="+261 34 00 000 00"></label><label>Adresse email<input v-model="authForm.email" required type="email" autocomplete="email" placeholder="vous@exemple.com"></label><label v-if="authMode !== 'forgot'">Mot de passe<input v-model="authForm.password" required type="password" autocomplete="current-password" placeholder="8 caractères minimum"></label><label v-if="authMode === 'register' || authMode === 'reset'">{{ authMode === 'reset' ? 'Confirmer le nouveau mot de passe' : 'Confirmer le mot de passe' }}<input v-model="authForm.password_confirmation" required type="password" placeholder="Répétez le mot de passe"></label><button v-if="authMode === 'login'" type="button" class="forgot-link" @click="authMode = 'forgot'">Mot de passe oublié ?</button><p v-if="error" class="error-message">{{ error }}</p><button class="button primary auth-submit" :disabled="busy">{{ busy ? 'Veuillez patienter…' : authMode === 'register' ? 'Créer mon compte' : authMode === 'forgot' ? 'Envoyer le lien' : authMode === 'reset' ? 'Réinitialiser le mot de passe' : 'Se connecter' }} <span>→</span></button><button v-if="authMode === 'forgot' || authMode === 'reset'" type="button" class="back-link" @click="authMode = 'login'">← Retour à la connexion</button></form><div class="auth-foot">Simple, collaboratif et toujours sous contrôle <span>✦</span></div></section>
  </main>

  <div v-else class="app-shell" :class="{ 'theme-dark': darkMode }">
    <aside class="sidebar"><a class="brand" href="#" @click.prevent="selectProject(activeProjectId)"><span class="brand-mark">✳</span> Trello<span class="brand-dot">.</span></a><div class="workspace-label">ESPACE DE TRAVAIL <button class="tiny-add" title="Créer un projet" @click="openProjectModal">＋</button></div><nav class="project-nav"><button v-for="(project, index) in projects" :key="project._id" class="project-link" :class="{ selected: String(project._id) === String(activeProjectId) }" @click="selectProject(project._id)"><span class="project-icon" :class="`color-${index % 5}`">{{ project.name?.slice(0, 1)?.toUpperCase() }}</span><span class="project-name">{{ project.name }}</span><span v-if="String(project._id) === String(activeProjectId)" class="nav-chevron">⌄</span></button><div v-if="!projects.length" class="empty-nav">Vos projets apparaîtront ici.</div></nav><button class="create-project-link" @click="openProjectModal"><span>＋</span> Créer un projet</button><div class="sidebar-bottom"><div class="upgrade-card"><span class="upgrade-spark">✦</span><strong>Un projet, une équipe.</strong><p>Gardez vos idées et vos tâches au même endroit.</p><span class="upgrade-art">↗</span></div><button class="profile-button" @click="openProfileModal"><span class="avatar">{{ initials }}</span><span class="profile-text"><strong>{{ user?.prenom }} {{ user?.nom }}</strong><small>Mon compte</small></span><span class="profile-menu" @click.stop="logout">↗</span></button></div></aside>
    <section class="main-area"><header class="topbar"><div class="breadcrumbs"><span>Projets</span><b>/</b><strong>{{ activeProject?.name || 'Vue d’ensemble' }}</strong></div><div class="top-actions"><label class="search-box"><span>⌕</span><input v-model="search" placeholder="Rechercher un ticket…"><kbd>⌘ K</kbd></label><button class="icon-button" title="Actualiser" @click="loadProjects">↻</button><button class="button primary small-button" @click="openTicketModal()"><span>＋</span> Nouveau ticket</button></div></header><div v-if="error" class="global-error"><span>{{ error }}</span><button @click="error = ''">×</button></div>
      <div class="content-wrap"><template v-if="activeProject"><section class="welcome-row"><div><div class="eyebrow">VOTRE ESPACE DE TRAVAIL <span class="live-dot"></span> {{ activeProject.status || 'Actif' }}</div><h1>{{ activeProject.name }}<span class="title-period">.</span></h1><p>{{ activeProject.description }}</p></div><div class="welcome-actions"><div class="avatar-stack"><span class="avatar avatar-small">{{ initials }}</span><span class="avatar avatar-small avatar-alt">{{ activeProject.name?.slice(0, 1) }}</span><span class="avatar avatar-more">+{{ activeProject.members?.length || 0 }}</span></div><button class="button outline" @click="modal = 'members'">Partager le projet <span>↗</span></button><button class="more-button" @click="modal = 'project-settings'">···</button></div></section>
      <section class="stats-grid"><article class="stat-card"><span class="stat-icon indigo">▤</span><span class="stat-label">Tickets au total</span><strong>{{ tickets.length }}</strong><small>dans ce projet</small><span class="stat-decoration">▤</span></article><article class="stat-card"><span class="stat-icon peach">◷</span><span class="stat-label">À terminer bientôt</span><strong>{{ dueSoonCount }}</strong><small>échéance sous 7 jours</small><span class="stat-decoration">◷</span></article><article class="stat-card"><span class="stat-icon mint">✓</span><span class="stat-label">Terminés</span><strong>{{ doneCount }}</strong><small>{{ tickets.length ? Math.round((doneCount / tickets.length) * 100) : 0 }}% des tickets</small><span class="stat-decoration">✓</span></article><article class="stat-card stat-highlight"><span class="stat-icon white-icon">✳</span><span class="stat-label">Gardez le rythme</span><strong>Chaque étape<br>compte.</strong><small>Un petit pas à la fois.</small><span class="highlight-orbit">✦</span></article></section>
      <section class="board-section"><div class="board-heading"><div><h2>Tableau des tickets <span class="count-pill">{{ tickets.length }}</span></h2><p>Organisez le travail et gardez un œil sur l’avancement.</p></div><div class="board-tools"><div class="filter-wrap"><span>☷</span><select v-model="filter"><option>Tous</option><option v-for="status in statuses" :key="status">{{ status }}</option></select></div><button class="icon-button view-toggle" title="Vue tableau">▦</button><div class="avatar-stack compact"><span class="avatar avatar-small">{{ initials }}</span><span class="avatar avatar-small avatar-alt">{{ activeProject.name?.slice(0, 1) }}</span></div></div></div><div class="kanban-board"><section v-for="(status, colIndex) in statuses" :key="status" class="kanban-column" @dragover.prevent @drop="onDrop($event, status)"><header class="column-heading"><div class="column-title"><span class="status-dot" :class="`status-${colIndex}`"></span><h3>{{ status }}</h3><span class="column-count">{{ visibleTickets.filter((ticket) => ticket.status === status).length }}</span></div><button class="column-add" :title="`Créer dans ${status}`" @click="openTicketModal(null, status)">＋</button></header><div class="ticket-list"><article v-for="ticket in visibleTickets.filter((item) => item.status === status)" :key="ticket._id" class="ticket-card" draggable="true" @dragstart="(event) => event.dataTransfer.setData('ticket-id', String(ticket._id))" @click="showTicket(ticket)"><div class="ticket-topline"><span class="ticket-type"><span class="type-square" :class="`type-${colIndex}`">▰</span> TICKET</span><button class="ticket-menu" @click.stop="openTicketModal(ticket)">···</button></div><h4>{{ ticket.title }}</h4><p class="ticket-description">{{ ticket.description }}</p><div class="ticket-meta"><span class="due-date" :class="{ overdue: ticket.estimate_date && new Date(ticket.estimate_date) < new Date() && ticket.status !== 'Terminé' }"><span>◷</span> {{ dueLabel(ticket.estimate_date) }}</span><span class="ticket-comments">☰ 0</span><div class="avatar-stack ticket-avatars"><span v-for="(assignee, i) in (ticket.assignee_ids || []).slice(0, 2)" :key="assignee" class="avatar avatar-tiny" :class="`avatar-color-${i}`">{{ String(assignee).slice(0, 2).toUpperCase() }}</span><span v-if="!ticket.assignee_ids?.length" class="unassigned">＋</span></div></div></article><button v-if="!visibleTickets.some((ticket) => ticket.status === status)" class="empty-column" @click="openTicketModal(null, status)"><span>＋</span><small>Ajouter un ticket</small></button></div><button class="add-ticket-row" @click="openTicketModal(null, status)"><span>＋</span> Ajouter un ticket</button></section></div></section></template><section v-else class="first-project"><div class="first-project-illustration">✳</div><span class="eyebrow">ON COMMENCE ?</span><h1>Votre prochain projet<br>commence ici.</h1><p>Créez un espace de travail pour organiser les tickets de votre équipe.</p><button class="button primary" @click="openProjectModal">＋ Créer mon premier projet</button></section></div>
    </section>

    <div v-if="modal" class="modal-backdrop" @click.self="modal = ''"><form v-if="modal === 'project'" class="modal-card" @submit.prevent="createProject"><button type="button" class="modal-close" @click="modal = ''">×</button><span class="eyebrow">NOUVEL ESPACE DE TRAVAIL</span><h2>Créer un projet</h2><p class="muted">Donnez un nom et un objectif à votre espace.</p><label>Nom du projet<input v-model="projectForm.name" required maxlength="120" placeholder="Ex. Refonte du site web"></label><label>Description<textarea v-model="projectForm.description" required rows="3" placeholder="Quel est l’objectif de ce projet ?"></textarea></label><div class="modal-actions"><button type="button" class="button outline" @click="modal = ''">Annuler</button><button class="button primary">Créer le projet <span>→</span></button></div></form>
      <form v-else-if="modal === 'ticket'" class="modal-card modal-wide" @submit.prevent="saveTicket"><button type="button" class="modal-close" @click="modal = ''">×</button><span class="eyebrow">{{ ticketForm._id ? 'MODIFIER LE TICKET' : 'NOUVEAU TICKET' }}</span><h2>{{ ticketForm._id ? 'Mettre à jour le ticket' : 'Créer un ticket' }}</h2><label>Titre<input v-model="ticketForm.title" required maxlength="160" placeholder="Ex. Préparer les maquettes"></label><label>Description<textarea v-model="ticketForm.description" required rows="4" placeholder="Décrivez le travail à réaliser…"></textarea></label><div class="form-row"><label>Statut<select v-model="ticketForm.status"><option v-for="status in statuses" :key="status">{{ status }}</option></select></label><label>Date d’estimation<input v-model="ticketForm.estimate_date" required type="date" :min="new Date().toISOString().slice(0, 10)"></label></div><div class="assignee-picker"><span class="assignee-label">Personnes assignées</span><div v-if="activeProject?.member_details?.length" class="assignee-options"><label v-for="member in activeProject.member_details" :key="member._id" class="assignee-option"><input v-model="ticketForm.assignee_ids" type="checkbox" :value="member._id"><span>{{ member.prenom }} {{ member.nom }}</span><small>{{ member.role === 'owner' ? 'Propriétaire' : member.role === 'admin' ? 'Administrateur' : 'Équipe' }}</small></label></div><p v-else class="muted">Aucun membre n’est encore disponible pour l’assignation.</p></div><p v-if="ticketForm._id && selectedTicket && String(selectedTicket.creator_id) === String(user?._id)" class="delete-line"><button type="button" class="danger-link" @click="deleteTicket(selectedTicket)">Supprimer ce ticket</button></p><div class="modal-actions"><button type="button" class="button outline" @click="modal = ''">Annuler</button><button class="button primary">{{ ticketForm._id ? 'Enregistrer' : 'Créer le ticket' }} <span>→</span></button></div></form>
      <form v-else-if="modal === 'members'" class="modal-card" @submit.prevent="inviteMember"><button type="button" class="modal-close" @click="modal = ''">×</button><span class="eyebrow">COLLABORATION</span><h2>Inviter un membre</h2><p class="muted">La personne doit déjà avoir créé un compte.</p><label>Email du membre<input v-model="memberForm.email" required type="email" placeholder="collegue@exemple.com"></label><label>Rôle<select v-model="memberForm.role"><option value="team">Équipe</option><option value="admin">Administrateur</option></select></label><div class="modal-actions"><button type="button" class="button outline" @click="modal = ''">Fermer</button><button class="button primary">Ajouter au projet <span>→</span></button></div></form>
      <form v-else-if="modal === 'profile'" class="modal-card" @submit.prevent="saveProfile"><button type="button" class="modal-close" @click="modal = ''">×</button><span class="eyebrow">VOTRE COMPTE</span><h2>Modifier le profil</h2><div class="form-row"><label>Prénom<input v-model="profileForm.prenom" required></label><label>Nom<input v-model="profileForm.nom" required></label></div><label>Téléphone<input v-model="profileForm.telephone" required></label><label>Adresse email<input v-model="profileForm.email" required type="email"></label><div class="modal-actions"><button type="button" class="button outline" @click="modal = ''">Annuler</button><button class="button primary">Enregistrer</button></div><button type="button" class="danger-link" @click="logout(); modal = ''">Se déconnecter</button></form>
      <div v-else-if="modal === 'project-settings'" class="modal-card"><button type="button" class="modal-close" @click="modal = ''">×</button><span class="eyebrow">PARAMÈTRES</span><h2>{{ activeProject?.name }}</h2><p class="muted">Statut : {{ activeProject?.status }}</p><div class="modal-actions"><button type="button" class="button outline" @click="modal = ''">Fermer</button><button type="button" class="button danger-button" @click="deleteProject">Supprimer le projet</button></div></div></div>

    <aside v-if="selectedTicket" class="detail-backdrop" @click.self="selectedTicket = null"><section class="detail-panel"><header class="detail-header"><span class="ticket-type"><span class="type-square type-1">▰</span> TICKET · {{ activeProject?.name }}</span><button class="modal-close" @click="selectedTicket = null">×</button></header><div class="detail-content"><span class="eyebrow">{{ selectedTicket.status }}</span><h2>{{ selectedTicket.title }}</h2><p class="detail-description">{{ selectedTicket.description }}</p><div class="detail-properties"><div><span>Échéance</span><strong>◷ {{ dueLabel(selectedTicket.estimate_date) }}</strong></div><div><span>Statut</span><select :value="selectedTicket.status" @change="changeStatus(selectedTicket, $event.target.value)"><option v-for="status in statuses" :key="status">{{ status }}</option></select></div></div><div class="detail-divider"></div><h3>Commentaires <span class="count-pill">{{ comments.length }}</span></h3><div class="comment-list"><article v-for="comment in comments" :key="comment._id" class="comment"><span class="avatar avatar-small">{{ comment.author?.prenom?.[0] || 'U' }}{{ comment.author?.nom?.[0] || '' }}</span><div class="comment-body"><div class="comment-author"><strong>{{ comment.author ? `${comment.author.prenom} ${comment.author.nom}` : 'Utilisateur' }}</strong><small>{{ comment.created_at ? new Date(comment.created_at).toLocaleDateString('fr-FR') : 'À l’instant' }}</small><button v-if="String(comment.author_id) === String(user?._id)" class="comment-delete" @click="deleteComment(comment)">×</button></div><p>{{ comment.body }}</p></div></article><p v-if="!comments.length" class="muted">Aucun commentaire pour le moment.</p></div><form class="comment-form" @submit.prevent="addComment"><span class="avatar avatar-small">{{ initials }}</span><div><textarea v-model="commentText" rows="3" placeholder="Écrire un commentaire…"></textarea><button class="button primary small-button">Commenter <span>→</span></button></div></form></div><footer class="detail-footer"><button class="button outline" @click="openTicketModal(selectedTicket)">Modifier le ticket</button><button v-if="String(selectedTicket.creator_id) === String(user?._id)" class="danger-link" @click="deleteTicket(selectedTicket)">Supprimer</button></footer></section></aside>
    <div v-if="toast" class="toast">✓ &nbsp;{{ toast }}</div>
  </div>
  <button class="theme-toggle" type="button" :aria-label="darkMode ? 'Passer en mode clair' : 'Passer en mode sombre'" :title="darkMode ? 'Passer en mode clair' : 'Passer en mode sombre'" @click="toggleTheme">
    <span aria-hidden="true">{{ darkMode ? '☀' : '☾' }}</span>
    {{ darkMode ? 'Mode clair' : 'Mode sombre' }}
  </button>
</template>
