<script setup>
import { ref, computed } from 'vue'
import { useQuasar } from 'quasar'
import { useLocalStorage } from '../composables/useLocalStorage'
import { PASS_GRADE } from '../constants'
import StudentDialog from '../components/StudentDialog.vue'

const $q = useQuasar()

const students = useLocalStorage('students', [
  { id: 1, name: 'Ali', grade: 80 },
  { id: 2, name: 'Sara', grade: 90 },
  { id: 3, name: 'Omar', grade: 55 },
])

const columns = [
  { name: 'name', label: 'Имя', field: 'name', align: 'left', sortable: true },
  { name: 'grade', label: 'Оценка', field: 'grade', align: 'center', sortable: true },
  {
    name: 'status',
    label: 'Статус',
    field: (row) => (row.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал'),
    align: 'center'
  },
  { name: 'actions', label: 'Действия', field: 'actions', align: 'right' },
]

const filter = ref('')
const selected = ref([])
const pagination = ref({
  sortBy: 'name',
  descending: false,
  page: 1,
  rowsPerPage: 5
})

const average = computed(() => {
  if (students.value.length === 0) return 0
  const sum = students.value.reduce((acc, s) => acc + s.grade, 0)
  return Math.round(sum / students.value.length)
})

const dialogOpen = ref(false)
const editing = ref(null)

function openAdd() {
  editing.value = null
  dialogOpen.value = true
}

function openEdit(row) {
  editing.value = row
  dialogOpen.value = true
}

function onSave({ name, grade }) {
  if (editing.value) {
    editing.value.name = name
    editing.value.grade = grade
    $q.notify({ type: 'positive', message: 'Данные сохранены' })
  } else {
    const nextId = students.value.reduce((m, s) => Math.max(m, s.id), 0) + 1
    students.value.push({ id: nextId, name, grade })
    $q.notify({ type: 'positive', message: `Студент ${name} добавлен` })
  }
}

/* ---------- УПРАЖНЕНИЕ 2: быстрое изменение оценки ---------- */
function promptGrade(row) {
  $q.dialog({
    title: 'Изменить оценку',
    message: `Новая оценка для ${row.name}:`,
    prompt: {
      model: String(row.grade),
      type: 'number',
      isValid: (val) => val !== '' && Number(val) >= 0 && Number(val) <= 100
    },
    cancel: 'Отмена',
    ok: { label: 'Сохранить', color: 'primary' },
    persistent: true
  }).onOk((val) => {
    const num = Number(val)
    if (isNaN(num) || num < 0 || num > 100) {
      $q.notify({ type: 'negative', message: 'Оценка должна быть от 0 до 100' })
      return
    }
    row.grade = num
    $q.notify({ type: 'positive', message: `Оценка ${row.name} обновлена: ${num}` })
  })
}

/* ---------- удаление с подтверждением ---------- */
function confirmDelete(row) {
  $q.dialog({
    title: 'Удаление',
    message: `Удалить студента ${row.name}?`,
    cancel: 'Отмена',
    ok: { label: 'Удалить', color: 'negative' },
    persistent: true
  }).onOk(() => {
    students.value = students.value.filter((s) => s.id !== row.id)
    selected.value = selected.value.filter((s) => s.id !== row.id)
    $q.notify({ type: 'info', message: 'Студент удалён' })
  })
}

function confirmDeleteSelected() {
  const ids = selected.value.map((s) => s.id)
  $q.dialog({
    title: 'Удаление',
    message: `Удалить выбранных студентов (${ids.length})?`,
    cancel: 'Отмена',
    ok: { label: 'Удалить', color: 'negative' },
    persistent: true
  }).onOk(() => {
    students.value = students.value.filter((s) => !ids.includes(s.id))
    selected.value = []
    $q.notify({ type: 'info', message: `Удалено: ${ids.length}` })
  })
}
</script>

<template>
  <q-page padding>
    <div class="row items-center q-mb-md">
      <div class="text-h5">Студенты</div>
      <q-space />
      <q-badge color="primary" class="q-pa-sm">
        Средний балл: {{ average }}
      </q-badge>
    </div>

    <div class="row q-gutter-sm q-mb-md">
      <q-btn color="primary" icon="add" label="Добавить" @click="openAdd" />
      <q-btn
        v-if="selected.length"
        color="negative"
        icon="delete"
        :label="`Удалить (${selected.length})`"
        @click="confirmDeleteSelected"
      />
    </div>

    <q-table
      title="Список студентов"
      :rows="students"
      :columns="columns"
      row-key="id"
      :filter="filter"
      v-model:pagination="pagination"
      :rows-per-page-options="[5, 10, 20]"
      selection="multiple"
      v-model:selected="selected"
      no-data-label="Студентов нет"
    >
      <template #top-right>
        <q-input v-model="filter" dense outlined debounce="300" placeholder="Поиск">
          <template #append>
            <q-icon name="search" />
          </template>
        </q-input>
      </template>

      <template #body-cell-grade="props">
        <q-td :props="props">
          <q-badge
            :color="props.row.grade >= PASS_GRADE ? 'positive' : 'negative'"
            :label="props.row.grade"
          />
        </q-td>
      </template>

      <template #body-cell-actions="props">
        <q-td :props="props">
          <q-btn
            flat
            round
            dense
            color="warning"
            icon="grade"
            @click="promptGrade(props.row)"
          />
          <q-btn
            flat
            round
            dense
            color="primary"
            icon="edit"
            @click="openEdit(props.row)"
          />
          <q-btn
            flat
            round
            dense
            color="negative"
            icon="delete"
            @click="confirmDelete(props.row)"
          />
        </q-td>
      </template>
    </q-table>

    <StudentDialog
      v-model="dialogOpen"
      :student="editing"
      @save="onSave"
    />
  </q-page>
</template>