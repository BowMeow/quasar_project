<script setup>
import { ref } from 'vue'

const subscribed = ref(false)
const skills = ['Vue', 'Quasar', 'JavaScript']
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none q-mb-md">Профиль</h1>

    <q-card flat bordered style="max-width: 380px">
      <q-card-section>
        <div class="text-h6">Татьяна Кабанова</div>
        <div class="text-subtitle2 text-grey-7">Frontend-разработчик</div>
      </q-card-section>

      <q-separator />

      <q-card-section class="row q-gutter-sm">
        <q-badge
          v-for="s in skills"
          :key="s"
          color="primary"
          :label="s"
        />
      </q-card-section>

      <q-card-actions>
        <q-btn
          :color="subscribed ? 'positive' : 'primary'"
          :icon="subscribed ? 'check' : 'person_add'"
          :label="subscribed ? 'Вы подписаны' : 'Подписаться'"
          no-caps
          @click="subscribed = !subscribed"
        />
        <q-btn flat color="primary" icon="mail" label="Написать" no-caps />
      </q-card-actions>
    </q-card>
  </q-page>
</template>