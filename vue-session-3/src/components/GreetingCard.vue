<script setup>
defineProps({
  name: { type: String, required: true },
  age: { type: Number, default: 18 },
  role: { type: String, default: 'Студент' },
})
</script>

<template>
  <div class="card">
    <h3>{{ name }}</h3>
    <p>Возраст: {{ age }}</p>
    <p>Роль: {{ role }}</p>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #e1e5ea;
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 10px;
  background: #fafbfc;
}
.card h3 { margin: 0 0 6px; color: #146645; }
.card p { margin: 2px 0; color: #4a5f69; font-size: 0.92rem; }
</style>