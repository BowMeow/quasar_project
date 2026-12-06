<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none q-mb-md">Контакты</h1>

    <q-list bordered separator>
      <!-- Строка 1: почта -->
      <q-item>
        <q-item-section avatar>
          <q-icon name="email" color="primary" />
        </q-item-section>
        <q-item-section>
          <q-item-label>Почта</q-item-label>
          <q-item-label caption>student@example.com</q-item-label>
        </q-item-section>
      </q-item>

      <!-- Строка 2: телефон -->
      <q-item>
        <q-item-section avatar>
          <q-icon name="phone" color="primary" />
        </q-item-section>
        <q-item-section>
          <q-item-label>Телефон</q-item-label>
          <q-item-label caption>+7 999 123-45-67</q-item-label>
        </q-item-section>
      </q-item>
    </q-list>
  </q-page>
</template>