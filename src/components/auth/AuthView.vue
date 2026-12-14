<script setup>
defineProps({
  authForm: { type: Object, required: true },
  authMode: { type: String, required: true },
  busy: { type: Boolean, default: false },
  darkMode: { type: Boolean, default: false },
  error: { type: String, default: '' },
})

defineEmits(['submit', 'toggle-account-mode', 'set-mode'])
</script>

<template>
  <main class="auth-layout" :class="{ 'theme-dark': darkMode }">
    <section class="auth-aside">
      <a class="brand brand-light" href="#"><span class="brand-mark">✳</span> Trello<span class="brand-dot">.</span></a>
      <div class="auth-message">
        <span class="eyebrow">VOTRE ESPACE DE TRAVAIL</span>
        <h1>Les grandes idées<br>avancent <em>ensemble.</em></h1>
        <p>Organisez les projets, suivez les tickets et faites avancer votre équipe, simplement.</p>
        <div class="auth-art">
          <div class="art-card"><span class="art-tag">EN COURS</span><strong>Refonte de l’expérience</strong><div class="art-progress"><i></i></div><div class="art-people"><b>AL</b><b>MD</b><b>+2</b></div></div>
          <div class="art-check">✓</div><div class="art-spark">✦</div>
        </div>
      </div>
      <small>© 2026 Trello. Travaillez mieux, ensemble.</small>
    </section>

    <section class="auth-main">
      <div class="auth-top">Pas encore de compte ? <button class="text-button" @click="$emit('toggle-account-mode')">{{ authMode === 'register' ? 'Se connecter' : 'Créer un compte' }}</button></div>
      <form class="auth-card" @submit.prevent="$emit('submit')">
        <div class="auth-icon">✳</div>
        <span class="eyebrow">{{ authMode === 'register' ? 'REJOIGNEZ VOTRE ÉQUIPE' : authMode === 'forgot' || authMode === 'reset' ? 'RÉCUPÉRATION DE COMPTE' : 'CONTENT DE VOUS REVOIR' }}</span>
        <h2>{{ authMode === 'register' ? 'Créer un compte' : authMode === 'forgot' ? 'Mot de passe oublié ?' : authMode === 'reset' ? 'Choisir un nouveau mot de passe' : 'Bienvenue à nouveau' }}</h2>
        <p class="muted">{{ authMode === 'forgot' ? 'Saisissez votre email pour recevoir un lien.' : authMode === 'reset' ? 'Choisissez un nouveau mot de passe pour votre compte.' : 'Connectez-vous pour retrouver vos projets.' }}</p>

        <div v-if="authMode === 'register'" class="form-row">
          <label>Prénom<input v-model="authForm.prenom" required autocomplete="given-name" placeholder="Ex. Aina"></label>
          <label>Nom<input v-model="authForm.nom" required autocomplete="family-name" placeholder="Ex. Rakoto"></label>
        </div>
        <label v-if="authMode === 'register'">Téléphone<input v-model="authForm.telephone" required autocomplete="tel" placeholder="+261 34 00 000 00"></label>
        <label>Adresse email<input v-model="authForm.email" required type="email" autocomplete="email" placeholder="vous@exemple.com"></label>
        <label v-if="authMode !== 'forgot'">Mot de passe<input v-model="authForm.password" required type="password" :autocomplete="authMode === 'reset' ? 'new-password' : 'current-password'" placeholder="8 caractères minimum"></label>
        <label v-if="authMode === 'register' || authMode === 'reset'">{{ authMode === 'reset' ? 'Confirmer le nouveau mot de passe' : 'Confirmer le mot de passe' }}<input v-model="authForm.password_confirmation" required type="password" placeholder="Répétez le mot de passe"></label>
        <button v-if="authMode === 'login'" type="button" class="forgot-link" @click="$emit('set-mode', 'forgot')">Mot de passe oublié ?</button>
        <p v-if="error" class="error-message">{{ error }}</p>
        <button class="button primary auth-submit" :disabled="busy">{{ busy ? 'Veuillez patienter…' : authMode === 'register' ? 'Créer mon compte' : authMode === 'forgot' ? 'Envoyer le lien' : authMode === 'reset' ? 'Réinitialiser le mot de passe' : 'Se connecter' }} <span>→</span></button>
        <button v-if="authMode === 'forgot' || authMode === 'reset'" type="button" class="forgot-link" @click="$emit('set-mode', 'login')">Retour à la connexion</button>
      </form>
    </section>
  </main>
</template>
