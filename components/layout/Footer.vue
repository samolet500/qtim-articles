<template>
  <footer class="page-footer">
    <div class="container">
      <div class="page-footer__content">
        <div class="page-footer__content-top">
          <div class="page-footer__info">
            <div class="page-footer__text">Is there a project?</div>
            <div class="page-footer__title">Let’s work together</div>
          </div>

          <div class="page-footer__contacts">
            <ContactItem
              class="page-footer__contact"
              title="For all questions"
              email="qtim@agency.com"
              tel="+7 (920) 278—00—68"
            />

            <ContactItem
              class="page-footer__contact"
              title="Office in Russia"
              address="139 Ruben Station Lake Drew, NM 52678"
              :is-icon="true"
            />

            <ContactItem
              class="page-footer__contact"
              title="Office in Dubai"
              address="139 Ruben Station Lake Drew, NM 52678"
              :is-icon="true"
            />
          </div>
        </div>

        <div class="page-footer__content-bottom">
          <div class="page-footer__left-side">
            <NuxtLink class="page-footer__link" to="#">Facebook</NuxtLink>
            <NuxtLink class="page-footer__link" to="#">Instagram</NuxtLink>
            <NuxtLink class="page-footer__link" to="#">Telegram</NuxtLink>
          </div>

          <div class="page-footer__right-side">
            <NuxtLink class="page-footer__link" to="#">Behance</NuxtLink>
            <NuxtLink class="page-footer__link" to="#">Linkedn</NuxtLink>
            <NuxtLink class="page-footer__link" to="#">Privacy Policy</NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<style lang="scss" scoped>
.page-footer {
  padding-top: 140px;
  padding-bottom: 30px;
  background: $color-purple-light;
  color: $color-black;
  overflow: hidden;

  &__content-top {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    width: 100%;
  }

  &__text {
    font-size: 16px;
    line-height: 120%;
  }

  &__text + &__title {
    margin-top: 56px;
  }

  &__title {
    font-size: 112px;
    line-height: 100%;
    text-decoration: underline;
    text-decoration-thickness: 1px;
    text-underline-offset: 14px;
  }

  &__contacts {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 36px;
    width: 100%;
    margin-top: 75px;
  }

  &__contact {
    width: 152px;
  }

  &__content-bottom {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-top: 273px;
  }

  &__content-bottom:before {
    content: "Go";
    position: absolute;
    left: 0;
    right: 0;
    bottom: calc(-210px);
    margin: 0 auto;
    display: flex;
    justify-content: center;
    width: 360px;
    height: 360px;
    padding-top: 120px;
    background: $color-black;
    border-radius: 50%;
    color: $color-white;
    font-size: 32px;
    box-sizing: border-box;
  }

  &__left-side,
  &__right-side {
    display: flex;
    align-items: center;
    gap: 32px;
  }

  &__link {
    font-size: 16px;
    line-height: 120%;
    letter-spacing: 1%;
    color: $color-black;
    text-decoration-thickness: 1px;
    text-underline-offset: 5px;
    transition: $transition;

    @include hover {
      color: $color-purple;
    }
  }
}
</style>
