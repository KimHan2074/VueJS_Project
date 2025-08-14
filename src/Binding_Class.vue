<script setup>
import { ref, reactive, computed } from 'vue'
  // Dùng ref
  const isActive = ref(true)
  const hasError = ref(false)

  // Dùng reactive
  const classObject = reactive({
    active: true,
    'has-error': false
  })

  // Dùng computed
  const classComputed = computed(() => ({
    active: isActive.value,
    'has-error': hasError.value,
    errorClass: ref('has-error')
  }))

  const changeActive = () => {
    isActive.value = !isActive.value
  }
</script>

<template>
  <button class="button" :class="{active: isActive, 'has-error': hasError}">Ref</button>
  <button class="button" :class="classObject">Reactive</button>
  <!-- // Binding class theo Object -->
  <button @click="changeActive" class="button" :class="classComputed">{{isActive ? 'Active' : 'Deactive'}}</button>
  <!-- // Binding class theo Array -->
  <button @click="changeActive" class="button" :class="['active', 'has-error', 'has-warning']">{{isActive ? 'Active' : 'Deactive'}}</button>
  <!-- //Hoàn toàn có thể sử dụng biểu thức trong khi binding class -->
  <button @click="changeActive" class="button" :class="[isActive ? 'active' : ''], errorClass, {'has-error': hasError}">{{isActive ? 'Active' : 'Deactive'}}</button>
</template>

<style>
.button {
  border: none;
  background: #ede9fe;
  color: #8b5cf6;
  padding: 10px 14px;
  border-radius: 6px;
  cursor: pointer;

  &:hover {
    background: #ede9fe;
  }
}

.active {
  background: #8b5cf6;
  color: #ede9fe;

  &:hover {
    background: #818cf8;
  }
}

.has-error {
  background: #ef4444;
  color: #fee2e2;

  &:hover {
    background: #f87171;
  }
}
</style>
