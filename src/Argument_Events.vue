<script setup>
import { ref, reactive, computed } from 'vue'

  const sayHi1 = () => {
    alert (`Xin chào 1`)
  }

  const sayHi2 = () => {
    alert (`Xin chào 2`)
  }

  const submit = () => {
    alert("Form submitted")
  }

</script>

<template>
  <!-- stop gọi là đối số sự kiện nó dùng để dừng lại/ không cho lan truyền events của phần tử con sang phần tử cha
    Nếu không dùng stop thì khi click vào bt2 rồi tiếp theo nó sẽ ăn sự kiện click đó cho btn1 
  -->

  <!-- <button @click = "sayHi1()">
    <button @click.stop = "sayHi2()">Say Hi 2</button>
    Say Hi 1
  </button> -->

  <!-- //////////////////////////////////////////////////// -->

  <!-- Có thể thêm nhiều đối số cho 1 sự kiện (cách nhau dấu chấm) -->
  <!-- 
      Đối số prevent: ngăn chặn hành vi mặc định khi bấm submit (ngăn chặn load lại trang sau khi thực hiện hàm submit) 
  -->

  <!-- <form @submit.prevent="submit">
   
    <button type="submit">Submit</button> 
  </form> -->

  <!-- //////////////////////////////////////////////////// -->

   
</template>

<style>

</style>