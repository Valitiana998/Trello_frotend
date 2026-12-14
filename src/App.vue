<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import AuthView from './components/auth/AuthView.vue'
import KanbanBoard from './components/dashboard/KanbanBoard.vue'
import ProjectStats from './components/dashboard/ProjectStats.vue'
import ThemeToggle from './components/layout/ThemeToggle.vue'
import ProjectModals from './components/projects/ProjectModals.vue'
import ProjectSidebar from './components/projects/ProjectSidebar.vue'
import TicketDetails from './components/tickets/TicketDetails.vue'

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
  <AuthView
    v-if="showAuth"
    :auth-form="authForm"
    :auth-mode="authMode"
    :busy="busy"
    :dark-mode="darkMode"
    :error="error"
    @submit="authenticate"
    @toggle-account-mode="authMode = authMode === 'register' ? 'login' : 'register'"
    @set-mode="authMode = $event"
  />

  <div v-else class="app-shell" :class="{ 'theme-dark': darkMode }">
    <ProjectSidebar
      :projects="projects"
      :active-project-id="activeProjectId"
      :user="user"
      :initials="initials"
      @select-project="selectProject"
      @create-project="openProjectModal"
      @open-profile="openProfileModal"
      @logout="logout"
    />
    <section class="main-area"><header class="topbar"><div class="breadcrumbs"><span>Projets</span><b>/</b><strong>{{ activeProject?.name || 'Vue d’ensemble' }}</strong></div><div class="top-actions"><label class="search-box"><span>⌕</span><input v-model="search" placeholder="Rechercher un ticket…"><kbd>⌘ K</kbd></label><button class="icon-button" title="Actualiser" @click="loadProjects">↻</button><button class="button primary small-button" @click="openTicketModal()"><span>＋</span> Nouveau ticket</button></div></header><div v-if="error" class="global-error"><span>{{ error }}</span><button @click="error = ''">×</button></div>
      <div class="content-wrap"><template v-if="activeProject"><section class="welcome-row"><div><div class="eyebrow">VOTRE ESPACE DE TRAVAIL <span class="live-dot"></span> {{ activeProject.status || 'Actif' }}</div><h1>{{ activeProject.name }}<span class="title-period">.</span></h1><p>{{ activeProject.description }}</p></div><div class="welcome-actions"><div class="avatar-stack"><span class="avatar avatar-small">{{ initials }}</span><span class="avatar avatar-small avatar-alt">{{ activeProject.name?.slice(0, 1) }}</span><span class="avatar avatar-more">+{{ activeProject.members?.length || 0 }}</span></div><button class="button outline" @click="modal = 'members'">Partager le projet <span>↗</span></button><button class="more-button" @click="modal = 'project-settings'">···</button></div></section>
      <ProjectStats :tickets="tickets" :due-soon-count="dueSoonCount" :done-count="doneCount" />
      <KanbanBoard
        :statuses="statuses"
        :tickets="tickets"
        :visible-tickets="visibleTickets"
        :filter="filter"
        :active-project="activeProject"
        :initials="initials"
        @update:filter="filter = $event"
        @create-ticket="openTicketModal"
        @show-ticket="showTicket"
        @edit-ticket="openTicketModal"
        @drop-ticket="onDrop"
      />
      </template><section v-else class="first-project"><div class="first-project-illustration">✳</div><span class="eyebrow">ON COMMENCE ?</span><h1>Votre prochain projet<br>commence ici.</h1><p>Créez un espace de travail pour organiser les tickets de votre équipe.</p><button class="button primary" @click="openProjectModal">＋ Créer mon premier projet</button></section></div>
    </section>

    <ProjectModals
      :modal="modal"
      :project-form="projectForm"
      :ticket-form="ticketForm"
      :member-form="memberForm"
      :profile-form="profileForm"
      :statuses="statuses"
      :active-project="activeProject"
      :selected-ticket="selectedTicket"
      :user="user"
      @close="modal = ''"
      @create-project="createProject"
      @save-ticket="saveTicket"
      @invite-member="inviteMember"
      @save-profile="saveProfile"
      @delete-ticket="deleteTicket"
      @logout="logout"
      @delete-project="deleteProject"
    />

    <TicketDetails
      v-if="selectedTicket"
      :selected-ticket="selectedTicket"
      :active-project="activeProject"
      :statuses="statuses"
      :comments="comments"
      :user="user"
      :initials="initials"
      :comment-text="commentText"
      @close="selectedTicket = null"
      @change-status="changeStatus"
      @delete-comment="deleteComment"
      @add-comment="addComment"
      @update:comment-text="commentText = $event"
    />

    <div v-if="toast" class="toast">✓ &nbsp;{{ toast }}</div>
  </div>
  <ThemeToggle :dark-mode="darkMode" @toggle="toggleTheme" />
</template>
