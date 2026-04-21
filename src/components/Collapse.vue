<template>
  <Transition name="collapse">
    <div v-if="isOpen" class="collapse-wrapper">
      <slot></slot>
    </div>
  </Transition>
</template>

<script setup>
defineProps({
  isOpen: {
    type: Boolean,
    default: true
  }
})
</script>

<style scoped>
.collapse-wrapper {
  overflow: hidden;
}

.collapse-enter-active,
.collapse-leave-active {
  transition: all 0.3s ease;
  max-height: 1000px;
  opacity: 1;
}

.collapse-enter-from,
.collapse-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>
