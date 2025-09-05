<script setup lang="ts">
const props = defineProps<{
  currentPage: number;
  totalPages: number;
}>();

const emit = defineEmits<{
  (e: "change", page: number): void;
}>();

const goToPage = (page: number) => {
  if (page > 0 && page <= props.totalPages) {
    emit("change", page);
  }
};
</script>

<template>
  <nav class="pagination">
    <button
      class="pagination__btn pagination__btn--prev"
      :disabled="currentPage === 1"
      @click="goToPage(currentPage - 1)"
    >
      <IconArrowRight />
    </button>

    <button
      v-for="page in totalPages"
      :key="page"
      class="pagination__btn"
      :class="{ active: page === currentPage }"
      @click="goToPage(page)"
    >
      {{ page }}
    </button>

    <button
      class="pagination__btn pagination__btn--next"
      :disabled="currentPage === totalPages"
      @click="goToPage(currentPage + 1)"
    >
      <IconArrowRight />
    </button>
  </nav>
</template>

<style lang="scss" scoped>
.pagination {
  display: flex;
  gap: 8px;
  justify-content: start;
  margin-top: 50px;

  &__btn {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    padding: 0;
    background: $color-gray-light;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    line-height: 100%;
    text-align: center;
    cursor: pointer;
    transition: $transition;

    &.active {
      background: $color-black;
      color: $color-white;
    }

    &:disabled {
      opacity: 0.5;
      color: $color-gray;
      cursor: default;
    }

    &--prev,
    &--next {
      border: 1px solid $color-gray-light-2;
      background: $color-white;
    }

    &--prev {
      transform: rotate(180deg);
    }

    &:not(:disabled):not(.active):hover {
      background: $color-gray-light-2;
    }
  }
}
</style>
