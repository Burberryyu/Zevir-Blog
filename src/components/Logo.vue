<script setup lang="ts">
const isDark = useDark()
</script>

<template>
  <img
    v-if="isDark"
    class="brand-logo"
    src="/logo-dark.svg"
    alt="Zevir"
    title="Zevir"
  >
  <img
    v-else
    class="brand-logo"
    src="/logo.svg"
    alt="Zevir"
    title="Zevir"
  >
</template>

<style scoped>
.brand-logo {
  width: 7rem;
  height: auto;
  display: block;
  margin-bottom: 0;
}

@media (max-width: 640px) {
  .brand-logo {
    width: 5.75rem;
  }
}
</style>
