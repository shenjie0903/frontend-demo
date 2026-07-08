<script setup lang="ts">
import MyFirst from './components/MyFirst.vue'
</script>

<template>
  <div class="app">
    <nav>
        <router-link to="/">首页</router-link> |
        <router-link to="/about">关于</router-link>
        <router-link to="/todo">Todo</router-link>
    </nav>

    <hr />

    <!--路由出口 -->
    <router-view />
  </div>
</template>

<script setup lang="ts">
</script>

<style>
  .app{
    padding: 40px;
    font-family: Arial, sans-serif;
  }
  nav {
    font-size:18px;
  }
  router-link{
    margin-right: 10px;
  }
</style>