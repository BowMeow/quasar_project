<script setup>
import { ref, computed } from 'vue'

const name = ref('')
const email = ref('')
const age = ref(null)
const agree = ref(false)
const submitted = ref(false)
const formRef = ref(null)

const nameRules = [
  (v) => (v && v.trim().length >= 2) || 'Минимум 2 символа',
]
const emailRules = [
  (v) => (v && v.includes('@') && v.includes('.')) || 'Некорректная почта',
]
const ageRules = [
  (v) => (v !== null && v !== '' && v >= 18 && v <= 100) || 'Возраст от 18 до 100',
]

const canSubmit = computed(() => agree.value)

function onSubmit() {
  submitted.value = true
}

function onReset() {
  name.value = ''
  email.value = ''
  age.value = null
  agree.value = false
  submitted.value = false
  formRef.value.resetValidation()
}
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none q-mb-md">Регистрация</h1>

    <q-card flat bordered style="max-width: 520px">
      <q-card-section>
        <q-form ref="formRef" @submit="onSubmit" @reset="onReset">
          <q-input
            v-model="name"
            label="Имя"
            outlined
            dense
            lazy-rules
            :rules="nameRules"
            class="q-mb-sm"
          />
          <q-input
            v-model="email"
            label="Почта"
            outlined
            dense
            lazy-rules
            :rules="emailRules"
            class="q-mb-sm"
          />
          <q-input
            v-model.number="age"
            type="number"
            label="Возраст"
            outlined
            dense
            lazy-rules
            :rules="ageRules"
            class="q-mb-sm"
          />

          <q-toggle v-model="agree" label="Согласен с условиями" />

          <div class="q-mt-md q-gutter-sm">
            <q-btn
              type="submit"
              color="primary"
              label="Отправить"
              no-caps
              :disable="!canSubmit"
            />
            <q-btn type="reset" flat label="Очистить" no-caps />
          </div>
        </q-form>

        <q-banner
          v-if="submitted"
          rounded
          class="bg-positive text-white q-mt-md"
        >
          Отправлено: {{ name }} / {{ email }} / {{ age }}
        </q-banner>
      </q-card-section>
    </q-card>
  </q-page>
</template>