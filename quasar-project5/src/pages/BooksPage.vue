<script setup>
import { ref, computed } from 'vue'
import { useQuasar } from 'quasar'
import { useLocalStorage } from '../composables/useLocalStorage'

const $q = useQuasar()

const books = useLocalStorage('books', [
  { id: 1, title: 'Война и мир', genre: 'Роман', pages: 1225, read: true },
  { id: 2, title: 'Преступление и наказание', genre: 'Роман', pages: 671, read: false },
  { id: 3, title: 'Мастер и Маргарита', genre: 'Мистика', pages: 480, read: true },
])

const columns = [
  { name: 'title', label: 'Название', field: 'title', align: 'left', sortable: true },
  { name: 'genre', label: 'Жанр', field: 'genre', align: 'left', sortable: true },
  { name: 'pages', label: 'Страниц', field: 'pages', align: 'center', sortable: true },
  { name: 'read', label: 'Прочитана', field: 'read', align: 'center' },
  { name: 'actions', label: 'Действия', field: 'actions', align: 'right' },
]

const filter = ref('')
const pagination = ref({
  sortBy: 'title',
  descending: false,
  page: 1,
  rowsPerPage: 5
})

const dialogOpen = ref(false)
const editing = ref(null)

const form = ref({ title: '', genre: '', pages: '', read: false })

function openAdd() {
  editing.value = null
  form.value = { title: '', genre: '', pages: '', read: false }
  dialogOpen.value = true
}

function openEdit(row) {
  editing.value = row
  form.value = { ...row }
  dialogOpen.value = true
}

const titleRules = [
  (val) => (val && val.trim().length >= 2) || 'Минимум 2 символа'
]
const genreRules = [
  (val) => (val && val.trim().length > 0) || 'Укажите жанр'
]
const pagesRules = [
  (val) => (val !== '' && val !== null) || 'Введите количество страниц',
  (val) => (Number(val) > 0) || 'Больше нуля'
]

function onSave() {
  const data = {
    title: form.value.title.trim(),
    genre: form.value.genre.trim(),
    pages: Number(form.value.pages),
    read: form.value.read
  }

  if (editing.value) {
    Object.assign(editing.value, data)
    $q.notify({ type: 'positive', message: 'Книга обновлена' })
  } else {
    const nextId = books.value.reduce((m, b) => Math.max(m, b.id), 0) + 1
    books.value.push({ id: nextId, ...data })
    $q.notify({ type: 'positive', message: `Книга «${data.title}» добавлена` })
  }

  dialogOpen.value = false
}

function confirmDelete(row) {
  $q.dialog({
    title: 'Удаление',
    message: `Удалить книгу «${row.title}»?`,
    cancel: 'Отмена',
    ok: { label: 'Удалить', color: 'negative' },
    persistent: true
  }).onOk(() => {
    books.value = books.value.filter((b) => b.id !== row.id)
    $q.notify({ type: 'info', message: 'Книга удалена' })
  })
}
</script>

<template>
  <q-page padding>
    <div class="row items-center q-mb-md">
      <div class="text-h5">Каталог книг</div>
      <q-space />
      <q-btn color="primary" icon="add" label="Добавить книгу" @click="openAdd" />
    </div>

    <q-table
      title="Книги"
      :rows="books"
      :columns="columns"
      row-key="id"
      :filter="filter"
      v-model:pagination="pagination"
      :rows-per-page-options="[5, 10, 20]"
      no-data-label="Книг нет"
    >
      <template #top-right>
        <q-input v-model="filter" dense outlined debounce="300" placeholder="Поиск">
          <template #append>
            <q-icon name="search" />
          </template>
        </q-input>
      </template>

      <template #body-cell-read="props">
        <q-td :props="props">
          <q-checkbox v-model="props.row.read" color="primary" />
        </q-td>
      </template>

      <template #body-cell-actions="props">
        <q-td :props="props">
          <q-btn flat round dense color="primary" icon="edit" @click="openEdit(props.row)" />
          <q-btn flat round dense color="negative" icon="delete" @click="confirmDelete(props.row)" />
        </q-td>
      </template>
    </q-table>

    <q-dialog v-model="dialogOpen" persistent>
      <q-card style="min-width: 360px">
        <q-card-section>
          <div class="text-h6">{{ editing ? 'Редактирование' : 'Новая книга' }}</div>
        </q-card-section>

        <q-form @submit.prevent="onSave">
          <q-card-section class="q-gutter-md">
            <q-input
              v-model="form.title"
              label="Название"
              outlined
              autofocus
              :rules="titleRules"
            />
            <q-input
              v-model="form.genre"
              label="Жанр"
              outlined
              :rules="genreRules"
            />
            <q-input
              v-model="form.pages"
              label="Количество страниц"
              type="number"
              outlined
              :rules="pagesRules"
            />
            <q-checkbox v-model="form.read" label="Прочитана" />
          </q-card-section>

          <q-card-actions align="right">
            <q-btn flat label="Отмена" v-close-popup />
            <q-btn color="primary" label="Сохранить" type="submit" />
          </q-card-actions>
        </q-form>
      </q-card>
    </q-dialog>
  </q-page>
</template>