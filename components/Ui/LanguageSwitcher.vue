<template>
  <button class="language-switcher">
    <iconUK class="language-switcher__icon" />
  </button>
</template>

<style lang="scss" scoped>
.language-switcher {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 52px;
  height: 52px;
  border: 2px solid $color-gray-light;
  background: $color-white;
  margin: 0;
  padding: 12px;
  border-radius: 50%;
  cursor: pointer;
  transition: $transition;

  @include hover {
    background: $color-gray-light;
  }

  &__icon {
    width: 24px;
    height: 24px;
  }
}
</style>
