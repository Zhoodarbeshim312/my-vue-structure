<script setup lang="ts">
import scss from './TheHome.module.scss'
</script>

<template>
  <section :class="scss.TheHome">
    <div class="container">
      <div :class="scss.content">
        <h1>About</h1>
      </div>
    </div>
  </section>
</template>
