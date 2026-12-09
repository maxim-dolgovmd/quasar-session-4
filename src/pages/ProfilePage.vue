<script setup>

import { ref, computed } from 'vue'

const profile = {
  name: 'Анна Смирнова',
  speciality: 'Frontend-разработчик',
  skills: ['Vue', 'Quasar', 'JavaScript'],
}

const subscribed = ref(false)

const followBtn = computed(() =>
  subscribed.value
    ? { label: 'Вы подписаны', color: 'positive', icon: 'check' }
    : { label: 'Подписаться', color: 'primary', icon: 'person_add' }
)

function toggleSubscribe() {
  subscribed.value = !subscribed.value
}
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none">Профиль</h1>

    <q-card flat bordered style="max-width: 360px">
      <q-card-section>
        <div class="text-h6">{{ profile.name }}</div>
        <div class="text-subtitle2 text-grey-7">{{ profile.speciality }}</div>
      </q-card-section>

      <q-card-section class="q-pt-none q-gutter-xs">
        <q-badge
          v-for="skill in profile.skills"
          :key="skill"
          color="secondary"
          :label="skill"
        />
      </q-card-section>

      <q-separator />

      <q-card-actions>
        <q-btn
          unelevated
          no-caps
          :color="followBtn.color"
          :icon="followBtn.icon"
          :label="followBtn.label"
          @click="toggleSubscribe"
        />
        <q-btn flat color="primary" icon="mail" label="Написать" no-caps />
      </q-card-actions>
    </q-card>
  </q-page>
</template>
