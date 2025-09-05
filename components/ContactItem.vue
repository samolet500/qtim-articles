<script setup lang="ts">
import type { IContact } from "~/types/contact.type";

const props = withDefaults(defineProps<IContact>(), {
  isIcon: false,
  address: "",
  tel: "",
  email: "",
});

const telLink = computed(() => {
  if (!props.email) return;
  const normalized = props.tel
    .replace(/[^\d+]/g, "") // убираем всё кроме цифр и +
    .replace(/(?!^)\+/g, ""); // оставляем только первый плюс
  return `tel:${normalized}`;
});

const mailLink = computed(() => {
  return `mailto:${props.email}`;
});
</script>

<template>
  <div class="contact" :class="{ 'contact--withicon': isIcon }">
    <p v-if="title" class="contact__title">{{ title }}</p>

    <div v-if="tel || email" class="contact__links">
      <a v-if="tel" class="contact__link contact__link--tel" :href="telLink"
        >+7 (920) 278—00—68</a
      >
      <a v-if="email" class="contact__link" :href="mailLink">{{ email }}</a>
    </div>

    <p v-if="address" class="contact__text">{{ address }}</p>
  </div>
</template>

<style lang="scss" scoped>
.contact {
  font-size: 16px;
  line-height: 120%;
  color: $color-black;

  &__title {
    margin-bottom: 12px;
  }

  &__links {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }

  &__link {
    color: $color-black;
    text-decoration: none;
    transition: $transition;

    @include hover {
      color: $color-purple;
    }
  }

  &__link--tel {
    pointer-events: none;
    @media (max-width: 768px) {
      pointer-events: auto; /* на мобилке кликабельна */
    }
  }

  &--withicon {
    padding-bottom: 40px;
    background-image: url("data:image/svg+xml;base64,PHN2ZyB3aWR0aD0nMzInIGhlaWdodD0nMzInIHZpZXdCb3g9JzAgMCAzMiAzMicgZmlsbD0nbm9uZScgeG1sbnM9J2h0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnJz48cmVjdCB3aWR0aD0nMzInIGhlaWdodD0nMzInIHJ4PScxNicgZmlsbD0nIzEwMTAxMCcvPjxwYXRoIGQ9J00xNy41IDIwLjVMMjAuNSAxMS41TDExLjUgMTQuNUwxNS4yNSAxNi43NUwxNy41IDIwLjVaJyBzdHJva2U9JyNFMkJFRkYnIHN0cm9rZS13aWR0aD0nMS40JyBzdHJva2UtbGluZWNhcD0ncm91bmQnIHN0cm9rZS1saW5lam9pbj0ncm91bmQnLz48L3N2Zz4K");
    background-size: 32px 32px;
    background-position: left bottom;
    background-repeat: no-repeat;
  }
}
</style>
