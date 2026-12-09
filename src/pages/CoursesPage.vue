<script setup>

const courses = [
  { id: 1, title: 'Основы JavaScript', category: 'Программирование' },
  { id: 2, title: 'Vue 3 с нуля', category: 'Frontend' },
  { id: 3, title: 'Quasar Framework', category: 'Frontend' },
  { id: 4, title: 'Node.js и Express', category: 'Backend' },
  { id: 5, title: 'Базы данных SQL', category: 'Backend' },
  { id: 6, title: 'UI/UX дизайн', category: 'Дизайн' },
]
</script>

<template>
  <q-page padding>
    <h1 class="text-h5 q-mt-none">Курсы: {{ courses.length }}</h1>

    <div class="row q-col-gutter-md">
      <div v-for="course in courses" :key="course.id" class="col-12 col-sm-6 col-md-4">
        <q-card flat bordered class="full-height">
          <q-card-section>
            <div class="text-h6">{{ course.title }}</div>
            <q-badge color="accent" :label="course.category" class="q-mt-sm" />
          </q-card-section>
        </q-card>
      </div>
    </div>
  </q-page>
</template>
