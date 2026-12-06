<script setup>
defineProps({
  todo: { type: Object, required: true },
})

defineEmits(['toggle', 'remove'])
</script>

<template>
  <li class="todo">
    <label class="todo__label">
      <input
        type="checkbox"
        :checked="todo.done"
        @change="$emit('toggle', todo.id)"
      >
      <span class="todo__title" :class="{ 'todo__title--done': todo.done }">
        {{ todo.title }}
      </span>
    </label>
    <button class="btn btn--danger" @click="$emit('remove', todo.id)">
      Удалить
    </button>
  </li>
</template>

<style scoped>
.todo {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding: 6px 0;
}
.todo__label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}
.todo__title { user-select: none; }
.todo__title--done { text-decoration: line-through; color: #8a97a6; }
.btn {
  padding: 6px 12px;
  border: 1px solid #c7ced6;
  border-radius: 6px;
  background: #fff;
  cursor: pointer;
}
.btn--danger { border-color: #e3b4ae; color: #b03a2e; }
.btn--danger:hover { background: #fbe9e6; }
</style>