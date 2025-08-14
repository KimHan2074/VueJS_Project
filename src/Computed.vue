<script setup>
import { reactive, computed } from 'vue'

const book = reactive({
  name: 'Vue 3 Guide',
  chapters: []
})

const addChapter = () => {
  book.chapters.push('Chapter')
}

const isPublished = computed(() => {
  return book.chapters.length > 0 ? 'Có' : 'Không'
})

</script>

<template>
  <p id="count">Book name: {{ book.name }}</p>
  <p id="count">Xuất bản: {{ isPublished }}</p>
  <button @click="addChapter">Add Chapter</button>
</template>

<style scoped></style>
