<template>
  <div class="card">
    <h2>{{ title }}</h2>
    <p>这是我的第一个 Vue 组件 ✌️</p>
    <button @click="count++">点了 {{ count }} 次</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 定义响应式数据
const count = ref(0)

// 组件 props
defineProps<{
  title?: string
}>()
</script>

<style scoped>
.card {
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  max-width: 300px;
  text-align: center;
}

button {
  margin-top: 12px;
  padding: 6px 12px;
  cursor: pointer;
}
</style>