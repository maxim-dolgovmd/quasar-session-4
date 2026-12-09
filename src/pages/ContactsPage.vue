<script setup>

const contacts = [
  { id: 'email', icon: 'email', value: 'info@students.example', caption: 'Почта' },
  { id: 'phone', icon: 'phone', value: '+7 (900) 123-45-67', caption: 'Телефон' },
]
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none">Контакты</h1>

    <q-list bordered separator style="max-width: 420px">
      <q-item v-for="c in contacts" :key="c.id">
        <q-item-section avatar>
          <q-icon :name="c.icon" color="primary" />
        </q-item-section>
        <q-item-section>
          <q-item-label>{{ c.value }}</q-item-label>
          <q-item-label caption>{{ c.caption }}</q-item-label>
        </q-item-section>
      </q-item>
    </q-list>
  </q-page>
</template>
