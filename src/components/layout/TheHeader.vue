<script setup lang="ts">
import { RouterLink } from 'vue-router'
import scss from './TheHeader.module.scss'
</script>

<template>
  <section :class="scss.TheHeader">
    <div class="container">
      <div :class="scss.content">
        <h1>Logo</h1>
        <nav :class="scss.nav">
          <RouterLink to="/">Main</RouterLink>
          <RouterLink to="/welcome">Welcome</RouterLink>
          <RouterLink to="/about">About</RouterLink>
        </nav>
      </div>
    </div>
  </section>
</template>
