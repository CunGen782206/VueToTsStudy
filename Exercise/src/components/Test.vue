<script setup lang="ts">
defineProps<{ name: string }>()
</script>

<template>
  <div class="card">
    用户：{{ name }}
  </div>
</template>