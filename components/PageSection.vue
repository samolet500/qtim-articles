<script setup lang="ts">
defineProps<{
  id?: string;
  className?: string;
}>();
</script>

<template>
  <section :id="id" :class="['page-section', className]">
    <div class="container">
      <div v-if="$slots.title" class="page-section__title">
        <slot name="title" />
      </div>
      <div class="page-section__content">
        <slot />
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.page-section {
  margin-top: 120px;
  margin-bottom: 80px;

  &__title {
    margin-bottom: 40px;

    & :deep(h1),
    & :deep(h2),
    & :deep(h3),
    & :deep(h4),
    & :deep(h5),
    & :deep(h6) {
      font-size: 84px;
      line-height: 100%;
    }
  }
}
</style>
