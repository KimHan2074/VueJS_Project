<script setup>
import { ref, reactive, computed } from 'vue'

  const isLogin = ref(true)
  const toggleLogin = () => {
    isLogin.value = !isLogin.value
  }

  const isVisiabled = ref(true)
  const toggleVisiabled = () => {
    isVisiabled.value = !isVisiabled.value
  }

  const userStatus = ref('online') /*['online', 'busy', 'away'] */
  const changeStatus = () => {
    if (userStatus.value === 'online'){
      userStatus.value = 'away'
    }
    else if (userStatus.value === 'away'){
      userStatus.value = 'busy'
    }
    else if(userStatus.value === 'busy'){
      userStatus.value = 'online'
    }
  }

</script>

<template>
  <!-- v-if/v-else-if/v-else -->
  <div>
    <h1 v-if="isLogin">Chào Mừng người dùng đã đăng nhập!</h1>
    <h1 v-else>Chào Mừng khách</h1>
    <button @click="toggleLogin">{{ isLogin ? 'Đăng xuất' : 'Đăng nhập' }}</button>
  </div>
  <br></br>
  <h1 v-if = "userStatus === 'online'">Người dùng đang online</h1>
  <h1 v-else-if = "userStatus === 'away'">Người dùng đang vắng mặt</h1>
  <h1 v-else-if = "userStatus === 'busy'">Người dùng đang bận</h1>
  <h1 v-else>Không rõ trạng thái</h1>
  <button @click="changeStatus">Thay đổi trạng thái</button>
  <!-- v-show  nó không xóa hay thêm phần tử vào DOM giống v-if mà nếu v-show=true thì có thuộc tính display còn v-show=false thì không có thuộc tính display--> 
  <br></br>
  <h1 v-show = "isVisiabled">Nội dung này ẩn hoặc hiển thị</h1>
  <button @click="toggleVisiabled">{{ isVisiabled ? 'Ẩn Đi' : 'Hiện ra' }}</button>
</template>

<style>

</style>