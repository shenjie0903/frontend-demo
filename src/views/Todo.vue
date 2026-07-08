<template>
    <div class="todo">
        <h1>TodoList</h1>

        <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          placeholder="输入待办，回车添加"
        />

        <ul>
            <TodoItem
            v-for="item in todos"
            :key="item.id"
            :item="item.text"
            />
        </ul>
    </div>
</template>

<script setup lang="ts">
    import { ref } from 'vue'
    import TodoItem from '../components/TodoItem.vue'

    interface Todo {
        id: number
        text: string
    }

    const newTodo = ref('')
    const todos = ref<Todo[]>([])

    function addTodo() {
        if (!newTodo.value.trim()) return

        todos.value.push({
            id: Date.now(),
            text: newTodo.value
        })

        newTodo.value =''
    }
</script>

<style scoped>
    .todo {
        max-width: 400px;
    }

    input {
        width: 100%;
        padding: 8px;
        margin-bottom:12px;
        box-sizing: border-box;
    }
</style>