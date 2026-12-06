<script setup>
import { ref } from 'vue'

/* ===== Упражнение 1. Hello Vue ===== */
const title = ref('Моё имя: Татьяна')
const university = 'МИСиС'
const course = 'Разработка интерфейсов'
function changeTitle() {
  title.value = 'Заголовок изменён'
}

/* ===== Упражнение 2. Счётчик с границами и шагом ===== */
const count = ref(0)
const step = ref(1)
const MIN = 0
const MAX = 20
function increase() {
  count.value = Math.min(MAX, count.value + step.value)
}
function decrease() {
  count.value = Math.max(MIN, count.value - step.value)
}

/* ===== Упражнение 3. Имя пользователя ===== */
const username = ref('')

/* ===== Упражнение 4. Блок, меняющий вид ===== */
const dark = ref(false)
</script>

<template>
  <main class="app">
    <!-- Упражнение 1 -->
    <section class="task">
      <h2>1. Hello Vue</h2>
      <h3>{{ title }}</h3>
      <p>Университет: {{ university }}</p>
      <p>Курс: {{ course }}</p>
      <button @click="changeTitle">Изменить заголовок</button>
    </section>

    <!-- Упражнение 2 -->
    <section class="task">
      <h2>2. Счётчик с границами и шагом</h2>
      <p>Значение: {{ count }}</p>
      <label>
        Шаг:
        <input type="number" v-model.number="step" min="1">
      </label>
      <div>
        <button :disabled="count <= MIN" @click="decrease">Уменьшить</button>
        <button :disabled="count >= MAX" @click="increase">Увеличить</button>
      </div>
    </section>

    <!-- Упражнение 3 -->
    <section class="task">
      <h2>3. Имя пользователя в реальном времени</h2>
      <input v-model.trim="username" placeholder="Введите имя">
      <p>{{ username ? 'Привет, ' + username : 'Введите имя' }}</p>
      <p :class="{ danger: username.length >= 12 }">
        Символов: {{ username.length }}
      </p>
      <button :disabled="username.length < 4">Регистрация</button>
    </section>

    <!-- Упражнение 4 -->
    <section class="task">
      <h2>4. Блок, меняющий вид</h2>
      <div :class="['box', dark ? 'dark' : 'light']">
        Это блок, который меняет вид.
      </div>
      <button @click="dark = !dark">
        {{ dark ? 'Включить светлый режим' : 'Включить тёмный режим' }}
      </button>
    </section>
  </main>
</template>

<style scoped>
.app {
  max-width: 700px;
  margin: 24px auto;
  padding: 0 16px;
  font-family: system-ui, sans-serif;
}

.task {
  border: 1px solid #e1e5ea;
  border-radius: 10px;
  padding: 16px 20px;
  margin-bottom: 16px;
  background: #fff;
}

.task h2 {
  margin-top: 0;
  font-size: 1.1rem;
  color: #146645;
}

.danger {
  color: red;
  font-weight: bold;
}

.box {
  padding: 16px;
  margin: 12px 0;
  border-radius: 8px;
  transition: background 0.2s, color 0.2s;
}

.light {
  background: #f5f5f5;
  color: #222;
}

.dark {
  background: #222;
  color: #f5f5f5;
}
</style>