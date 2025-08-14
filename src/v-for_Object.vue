<script setup>
import { ref, reactive, computed } from 'vue'
  
  const users = ref([
    {
      lastname: "Doe",
      age: 23,
      isActive: true
    },
    {
      lastname: "Doe1",
      age: 24,
      isActive: false
    },
    {
      lastname: "Doe2",
      age: 25,
      isActive: false
    },
    {
      lastname: "Do3",
      age: 26,
      isActive: true
    },
  ])

</script>

<template>
  <!-- Lặp qua mảng
      Lặp qua đối tượng
      Sử dụng với template
      Truy cập vào chỉ số
      Sử dụng Key -->

  <!-- v-for có thể kết hợp với v-if để render ra một danh sách nào đó dựa trên điều kiện -->
  <ul>
    <template v-for = "( user, index) in users">
      <li v-if = "user.isActive" :key="user.lastname">{{user.lastname}}: {{ user.isActive ? 'Actice' : 'Deactive' }} ({{ index }})</li>
    </template>
    <!-- Nếu kết hợp với v-if thì v-for bỏ thẻ template và :key sẽ ở chỗ v-if (bắt buộc phải có :key) -->
    <!-- Nếu không kết hợp v-if thì :key bỏ chỗ v-for và không dùng thẻ template -->
  </ul>
</template>

<style>

</style>