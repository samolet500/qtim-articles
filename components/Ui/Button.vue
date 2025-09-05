<template>
  <button class="ui-button">
    <slot />
  </button>
</template>

<style lang="scss" scoped>
.ui-button {
  padding: 16px 32px;
  border-radius: 42px;
  color: $color-white;
  background: $color-black;
  border: 1px solid $color-black;
  font-size: 20px;
  line-height: 100%;
  cursor: pointer;
  transition: $transition;

  @include hover {
    background: $color-gray-light;
    color: $color-black;
  }
}
</style>
