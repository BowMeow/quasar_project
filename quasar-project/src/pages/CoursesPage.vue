<script setup>
import { computed } from 'vue'

const courses = [
  { id: 1, title: 'Vue с нуля', category: 'Программирование' },
  { id: 2, title: 'UX-дизайн', category: 'Дизайн' },
  { id: 3, title: 'SQL для аналитика', category: 'Данные' },
  { id: 4, title: 'JavaScript', category: 'Программирование' },
  { id: 5, title: 'Figma', category: 'Дизайн' },
  { id: 6, title: 'Python', category: 'Программирование' },
]

const coursesCount = computed(() => courses.length)
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none q-mb-md">
      Курсы (всего: {{ coursesCount }})
    </h1>

    <div class="row q-col-gutter-md">
      <div
        v-for="c in courses"
        :key="c.id"
        class="col-12 col-sm-6 col-md-4"
      >
        <q-card flat bordered>
          <q-card-section>
            <div class="text-h6">{{ c.title }}</div>
            <div class="text-caption text-grey-7">{{ c.category }}</div>
          </q-card-section>
        </q-card>
      </div>
    </div>
  </q-page>
</template>