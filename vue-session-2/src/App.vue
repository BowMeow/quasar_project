<script setup>
import { ref, computed } from 'vue'

/* ===== 2.1. Оценка словами ===== */
const grade = ref(75)

/* ===== 2.2. Список покупок ===== */
const items = ref([])
const newItem = ref('')
let nextItemId = 1
function addItem() {
  const name = newItem.value.trim()
  if (!name) return
  items.value.push({ id: nextItemId++, name })
  newItem.value = ''
}
function removeItem(id) {
  items.value = items.value.filter((i) => i.id !== id)
}
const itemsCount = computed(() => items.value.length)

/* ===== 2.3. Каталог курсов ===== */
const courses = ref([
  { id: 1, title: 'Vue с нуля', category: 'Программирование' },
  { id: 2, title: 'UX-дизайн', category: 'Дизайн' },
  { id: 3, title: 'SQL для аналитика', category: 'Данные' },
  { id: 4, title: 'JavaScript', category: 'Программирование' },
])
const courseSearch = ref('')
const courseCategory = ref('Все')
const filteredCourses = computed(() => {
  const q = courseSearch.value.trim().toLowerCase()
  return courses.value.filter((c) => {
    const byName = c.title.toLowerCase().includes(q)
    const byCat = courseCategory.value === 'Все' || c.category === courseCategory.value
    return byName && byCat
  })
})

/* ===== 2.4. Статистика оценок ===== */
const statStudents = ref([
  { id: 1, name: 'Петя', grade: 80 },
  { id: 2, name: 'Вася', grade: 90 },
  { id: 3, name: 'Маша', grade: 55 },
])
const PASS = 60
const maxGrade = computed(() =>
  statStudents.value.length ? Math.max(...statStudents.value.map((s) => s.grade)) : null
)
const minGrade = computed(() =>
  statStudents.value.length ? Math.min(...statStudents.value.map((s) => s.grade)) : null
)
const avgGrade = computed(() => {
  if (!statStudents.value.length) return 0
  return statStudents.value.reduce((a, s) => a + s.grade, 0) / statStudents.value.length
})
const passedCount = computed(
  () => statStudents.value.filter((s) => s.grade >= PASS).length
)
function changeStatGrade(s, delta) {
  s.grade = Math.min(100, Math.max(0, s.grade + delta))
}
</script>

<template>
  <main class="app">
    <!-- 2.1 -->
    <section class="task">
      <h2>2.1 Оценка словами</h2>
      <input type="number" v-model.number="grade">
      <p v-if="grade < 0 || grade > 100">Ошибка: число от 0 до 100</p>
      <p v-else-if="grade >= 90">Отлично</p>
      <p v-else-if="grade >= 75">Хорошо</p>
      <p v-else-if="grade >= 60">Удовлетворительно</p>
      <p v-else>Не сдал</p>
    </section>

    <!-- 2.2 -->
    <section class="task">
      <h2>2.2 Список покупок</h2>
      <p>Количество: {{ itemsCount }}</p>
      <form @submit.prevent="addItem">
        <input v-model="newItem" placeholder="Название">
        <button type="submit">Добавить</button>
      </form>
      <ul v-if="items.length">
        <li v-for="i in items" :key="i.id">
          {{ i.name }}
          <button @click="removeItem(i.id)">Удалить</button>
        </li>
      </ul>
      <p v-else>Список пуст</p>
    </section>

    <!-- 2.3 -->
    <section class="task">
      <h2>2.3 Каталог курсов</h2>
      <input v-model="courseSearch" placeholder="Поиск по названию">
      <select v-model="courseCategory">
        <option>Все</option>
        <option>Программирование</option>
        <option>Дизайн</option>
        <option>Данные</option>
      </select>
      <ul v-if="filteredCourses.length">
        <li v-for="c in filteredCourses" :key="c.id">
          {{ c.title }} — {{ c.category }}
        </li>
      </ul>
      <p v-else>Ничего не найдено</p>
    </section>

    <!-- 2.4 -->
    <section class="task">
      <h2>2.4 Статистика оценок</h2>
      <div class="stats">
        <span>Максимум: {{ maxGrade ?? '—' }}</span>
        <span>Минимум: {{ minGrade ?? '—' }}</span>
        <span>Средний: {{ avgGrade.toFixed(1) }}</span>
        <span>Сдали: {{ passedCount }}</span>
      </div>
      <ul>
        <li v-for="s in statStudents" :key="s.id">
          {{ s.name }}: {{ s.grade }}
          <button @click="changeStatGrade(s, 5)">+5</button>
          <button @click="changeStatGrade(s, -5)">-5</button>
        </li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
.app { max-width: 700px; margin: 24px auto; padding: 0 16px; font-family: system-ui, sans-serif; }
.task { border: 1px solid #e1e5ea; border-radius: 10px; padding: 16px 20px; margin-bottom: 16px; background: #fff; }
.task h2 { margin-top: 0; font-size: 1.1rem; color: #146645; }
.stats { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 12px; }
</style>