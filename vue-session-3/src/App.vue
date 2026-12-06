<script setup>
import { ref, computed } from 'vue'
import GreetingCard from './components/GreetingCard.vue'
import CounterButton from './components/CounterButton.vue'
import InfoBox from './components/InfoBox.vue'
import TodoItem from './components/TodoItem.vue'
import { useLocalStorage } from './composables/useLocalStorage'

/* ===== 3.1. Карточка приветствия ===== */
const people = [
  { id: 1, name: 'Петя', age: 20, role: 'Студент' },
  { id: 2, name: 'Вася', age: 22, role: 'Ассистент' },
  { id: 3, name: 'Катя' },
]

/* ===== 3.2. Счётчик с событием ===== */
const apples = ref(0)
const pears = ref(0)
const sum = computed(() => apples.value + pears.value)

/* ===== 3.4. Список задач ===== */
const todos = useLocalStorage('todos-demo', [])
const newTitle = ref('')
let nextId = 1
function addTodo() {
  const t = newTitle.value.trim()
  if (!t) return
  todos.value.push({ id: nextId++, title: t, done: false })
  newTitle.value = ''
}
function toggle(id) {
  const t = todos.value.find((x) => x.id === id)
  if (t) t.done = !t.done
}
function remove(id) {
  todos.value = todos.value.filter((t) => t.id !== id)
}
function clearDone() {
  todos.value = todos.value.filter((t) => !t.done)
}
const remaining = computed(() => todos.value.filter((t) => !t.done).length)
const hasDone = computed(() => todos.value.some((t) => t.done))
</script>

<template>
  <main class="app">
    <!-- 3.1 -->
    <section class="task">
      <h2>3.1 Карточка приветствия</h2>
      <GreetingCard
        v-for="p in people"
        :key="p.id"
        :name="p.name"
        :age="p.age"
        :role="p.role"
      />
    </section>

    <!-- 3.2 -->
    <section class="task">
      <h2>3.2 Счётчик с событием</h2>
      <CounterButton label="Яблоки" :step="5" @change="apples = $event" />
      <CounterButton label="Груши" :step="5" @change="pears = $event" />
      <p>Сумма: {{ sum }}</p>
    </section>

    <!-- 3.3 -->
    <section class="task">
      <h2>3.3 Блок со слотами</h2>
      <InfoBox>
        <p>Только содержимое.</p>
      </InfoBox>
      <InfoBox>
        <template #header>Заголовок</template>
        <p>Содержимое.</p>
      </InfoBox>
      <InfoBox>
        <template #header>Важно</template>
        <p>Содержимое с подвалом.</p>
        <template #footer>Подвал виден</template>
      </InfoBox>
    </section>

    <!-- 3.4 -->
    <section class="task">
      <h2>3.4 Список задач из компонентов</h2>
      <form @submit.prevent="addTodo">
        <input v-model="newTitle" placeholder="Новая задача">
        <button type="submit">Добавить</button>
      </form>
      <p>Осталось: {{ remaining }}</p>
      <ul class="list" v-if="todos.length">
        <TodoItem
          v-for="t in todos"
          :key="t.id"
          :todo="t"
          @toggle="toggle"
          @remove="remove"
        />
      </ul>
      <p v-else>Список пуст</p>
      <button v-if="hasDone" @click="clearDone">Очистить выполненные</button>
    </section>
  </main>
</template>

<style scoped>
.app { max-width: 700px; margin: 24px auto; padding: 0 16px; font-family: system-ui, sans-serif; }
.task { border: 1px solid #e1e5ea; border-radius: 10px; padding: 16px 20px; margin-bottom: 16px; background: #fff; }
.task h2 { margin-top: 0; font-size: 1.1rem; color: #146645; }
.list { list-style: none; padding: 0; margin: 8px 0 0; }
</style>