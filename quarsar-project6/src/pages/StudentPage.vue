<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useStudentsStore } from '../stores/students'
import { PASS_GRADE } from '../constants'
import { useQuasar } from 'quasar'

const route = useRoute()
const store = useStudentsStore()
const $q = useQuasar()

const studentId = computed(() => Number(route.params.id))
const student = computed(() =>
  store.students.find(s => s.id === studentId.value) || null)

async function raise() {
  if (!student.value) return
  const oldGrade = student.value.grade
  if (oldGrade >= 100) {
    $q.notify({ type: 'info', message: 'Оценка уже максимальная (100)' })
    return
  }
  const ok = await store.raiseGrade(student.value.id)
  if (ok) {
    $q.notify({ type: 'positive', message: `Оценка повышена: ${oldGrade} → ${student.value.grade}` })
  } else {
    $q.notify({ type: 'negative', message: store.error || 'Не удалось повысить' })
  }
}
</script>

<template>
  <q-page padding>
    <q-btn flat icon="arrow_back" label="Назад к списку" :to="{ name: 'students' }" class="q-mb-md" />

    <q-spinner v-if="store.loading" color="primary" size="40px" />
    <div v-else-if="!store.loaded">Данные ещё не загружены.</div>

    <q-card v-else-if="student" flat bordered>
      <q-card-section>
        <div class="text-h5">{{ student.name }}</div>
        <p>ID: {{ student.id }}</p>
        <p>Оценка: {{ student.grade }}</p>
        <q-badge :color="student.grade >= PASS_GRADE ? 'positive' : 'negative'">
          {{ student.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал' }}
        </q-badge>
      </q-card-section>
      <q-card-actions>
        <q-btn color="primary" icon="trending_up" label="Повысить оценку на 5"
          :disable="student.grade >= 100 || store.busy" :loading="store.saving" @click="raise" />
      </q-card-actions>
    </q-card>

    <q-banner v-else class="bg-negative text-white">
      Студент с ID {{ route.params.id }} не найден.
    </q-banner>
  </q-page>
</template>