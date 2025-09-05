<template>
  <header class="page-header">
    <NuxtLink to="/">
      <IconLogo />
    </NuxtLink>

    <div class="page-header__content">
      <div class="page-header__menu">
        <NuxtLink class="page-header__menu-item" to="/works">Works</NuxtLink>
        <NuxtLink class="page-header__menu-item" to="/about">About</NuxtLink>
      </div>

      <div class="page-header__buttons">
        <UiLanguageSwitcher />
        <UiButton>Let’s work</UiButton>
      </div>
    </div>
  </header>
</template>

<style lang="scss" scoped>
.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 34px 47px;

  &__content {
    display: flex;
    align-items: center;
    gap: 91px;
  }

  &__menu {
    display: flex;
    align-items: center;
    gap: 58px;
  }

  &__menu-item {
    position: relative;
    color: $color-black;
    text-decoration: none;
    font-size: 20px;
    line-height: 100%;

    &:after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 1px;
      background-color: $color-gray;
      transform: scaleX(0);
      transform-origin: center;
      transition: transform 0.2s ease;
    }

    @include hover {
      &:after {
        transform: scaleX(1);
      }
    }
  }

  &__buttons {
    display: flex;
    align-items: center;
    gap: 16px;
  }
}
</style>
