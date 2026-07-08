<template>
    <li class="todo-item">
        {{ text }}
    </li>
</template>

<script setup lang="ts">
    defineProps<{
        text: string
    }>()
</script>

<style scoped>
    .todo-item{
        padding: 8px;
        border-bottom: 1px solid #eee;
    }
</style>