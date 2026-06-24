<script setup>
import { ref } from 'vue'

const currentDate = ref(new Date().toLocaleDateString('ru-RU'))
</script>

<template>
  <div>
    <h1>Текущая дата: {{ currentDate }}</h1>
  </div>
</template>
