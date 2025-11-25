<template>
  <button class="btn-primary" @click="handleClick">
    <slot>{{ label }}</slot>
  </button>
</template>

<script lang="ts">
export default {
  name: 'ButtonPrimary',
  props: {
    label: {
      type: String,
      default: 'Bouton',
    },
  },
  emits: ['click'],
  methods: {
    handleClick() {
      this.$emit('click')
    },
  },
}
</script>

<style scoped lang="scss">
@use '../scss/foundations/variables' as *;
@use '../scss/foundations/functions' as *;
@use '../scss/foundations/mixins' as *;

.btn-primary {
  padding: rem(12) rem(24);
  font-size: rem(14);
  font-weight: 600;
  border: none;
  border-radius: rem(6);
  background-color: $primary-color;
  color: white;
  cursor: pointer;
  transition:
    background-color 0.3s ease,
    transform 0.2s ease;
  text-transform: uppercase;
  letter-spacing: rem(1);

  &:hover {
    background-color: $secondary-color;
    transform: translateY(rem(-2));
  }

  &:active {
    transform: translateY(0);
  }

  // Petit écran
  @include small-only {
    padding: rem(10) rem(18);
    font-size: rem(12);
  }

  // Écran moyen
  @include medium-up {
    padding: rem(14) rem(28);
    font-size: rem(15);
  }

  // Grand écran
  @include large-up {
    padding: rem(16) rem(32);
    font-size: rem(16);
  }
}
</style>
