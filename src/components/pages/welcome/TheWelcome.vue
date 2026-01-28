<script setup lang="ts">
import scss from './TheWelcome.module.scss'
</script>

<template>
  <section :class="scss.TheWelcome">
    <div class="container">
      <div :class="scss.content">
        <h1>Welcome</h1>
      </div>
    </div>
  </section>
</template>
