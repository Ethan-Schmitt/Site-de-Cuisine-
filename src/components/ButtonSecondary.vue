<template>
  <button class="btn-secondary" @click="handleClick">
    <slot>{{ label }}</slot>
  </button>
</template>

<script lang="ts">
export default {
  name: 'ButtonSecondary',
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

.btn-secondary {
  padding: rem(12) rem(24);
  font-size: rem(14);
  font-weight: 600;
  border: rem(2) solid $secondary-color;
  border-radius: rem(6);
  background-color: transparent;
  color: $secondary-color;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: rem(1);

  &:hover {
    background-color: $secondary-color;
    color: white;
    transform: translateY(rem(-2));
  }

  &:active {
    transform: translateY(0);
  }

  // Petit écran
  @include small-only {
    padding: rem(10) rem(18);
    font-size: rem(12);
    border-width: rem(1.5);
  }

  // Écran moyen
  @include medium-up {
    padding: rem(14) rem(28);
    font-size: rem(15);
    border-width: rem(2);
  }

  // Grand écran
  @include large-up {
    padding: rem(16) rem(32);
    font-size: rem(16);
    border-width: rem(2);
  }
}
</style>
