<template>
  <div class="auth-page">
    <div class="auth-card">
      <h1>Mon compte</h1>

      <Loader v-if="loading" />

      <form v-else class="auth-form" @submit.prevent="handleSubmit">
        <p class="hint">Ton adresse actuelle : <strong>{{ currentEmail }}</strong></p>
        <label for="email">Nouvelle adresse email</label>
        <input id="email" type="email" v-model="email" required maxlength="255" autocomplete="email" />

        <label for="password">Mot de passe actuel</label>
        <input id="password" type="password" v-model="password" required autocomplete="current-password" />

        <button type="submit" :disabled="saving" :aria-busy="saving">
          <span v-if="saving">Les lutins changent l'étiquette...</span>
          <span v-else>Changer mon email</span>
        </button>
        <div v-if="errorMsg" class="error-msg" role="alert">{{ errorMsg }}</div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ ssr: false })

import { ref, computed, onMounted } from 'vue'
import { useLazyQuery, useMutation } from '@vue/apollo-composable'
import { ME_QUERY, UPDATE_MY_EMAIL_MUTATION } from '~/graphql/queries'
import { useAuth } from '~/composables/useAuth'
import { useToast } from '~/composables/useToast'
import { validateEmail } from '~/utils/email'

const { requireAuth, getToken, setAuthData } = useAuth()
requireAuth()
const { success } = useToast()

const loading = ref(true)
const saving = ref(false)
const email = ref('')
const password = ref('')
const errorMsg = ref('')

const { result, load } = useLazyQuery(ME_QUERY, undefined, { fetchPolicy: 'network-only' })
const currentEmail = computed(() => result.value?.me?.email || '')

onMounted(async () => {
  if (process.client && getToken()) {
    try {
      await load()
    } finally {
      loading.value = false
    }
  }
})

const { mutate } = useMutation(UPDATE_MY_EMAIL_MUTATION)

async function handleSubmit() {
  errorMsg.value = ''
  if (!validateEmail(email.value)) {
    errorMsg.value = 'Format d\'email invalide'
    return
  }

  saving.value = true
  try {
    const res = await mutate({ email: email.value, password: password.value })
    const user = res?.data?.updateMyEmail
    const token = getToken()
    if (user && token) setAuthData(token, user.id, user.email)
    success('Adresse mise à jour ✉️ Tes loteries te suivent !')
    await navigateTo('/my-loteries')
  } catch (err: unknown) {
    errorMsg.value = err instanceof Error ? err.message : 'Erreur lors du changement d\'email'
  } finally {
    saving.value = false
  }
}
</script>

<style scoped>
.auth-page {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding-bottom: 1vh;
}

.auth-card {
  background: var(--color-bg-glass);
  border-radius: var(--border-radius-xl);
  box-shadow: var(--shadow-lg);
  padding: var(--spacing-xl) calc(var(--spacing-xl) + 0.5rem);
  max-width: 350px;
  width: 100%;
  z-index: 20;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.auth-form label {
  font-weight: var(--font-weight-semibold);
}

.auth-form input {
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-md);
  font-size: var(--font-size-base);
  background: var(--color-bg-light);
}

.hint {
  margin: 0;
  color: var(--color-text);
  font-size: var(--font-size-sm);
  text-align: center;
}

.error-msg {
  color: var(--color-error);
  background: var(--color-error-bg);
  border: 1px solid #f8bcbc;
  border-radius: var(--border-radius-sm);
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-sm);
  text-align: center;
}

@media (max-width: 768px) {
  .auth-page { padding: 2vh var(--spacing-sm) 0; box-sizing: border-box; }
  .auth-card { padding: var(--spacing-md) var(--spacing-sm); max-width: 100%; box-sizing: border-box; }
}
</style>
