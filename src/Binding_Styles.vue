<script setup>
import { ref, reactive, computed } from 'vue'
  const color = ref('red')
  const background = ref('blue')
  const fontSize = ref(30)

  const styleObject = reactive({
    border: 'none',
    borderRadius: '6px'
  })

</script>

<template>
  <button :style="[{color, 
                    background, 
                    fontSize: fontSize + 'px'
                    },
                    styleObject
                  ]">Button</button>
  
</template>

<style>

</style>
