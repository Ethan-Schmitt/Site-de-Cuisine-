<template>
  <button class="btn-tertiary" @click="handleClick">
    <slot>{{ label }}</slot>
  </button>
</template>

<script lang="ts">
export default {
  name: 'ButtonTertiary',
  props: {
    label: {
      type: String,
      default: 'Bouton'
    }
  },
  emits: ['click'],
  methods: {
    handleClick() {
      this.$emit('click');
    }
  }
}
</script>

<style scoped lang="scss">
@use '../scss/foundations/variables' as *;
@use '../scss/foundations/functions' as *;
@use '../scss/foundations/mixins' as *;

.btn-tertiary {
  padding: rem(12) rem(24);
  font-size: rem(14);
  font-weight: 600;
  border: none;
  border-radius: rem(6);
  background: linear-gradient(135deg, $primary-color, $secondary-color);
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: rem(1);
  box-shadow: 0 rem(4) rem(12) rgba(78, 97, 246, 0.3);

  &:hover {
    box-shadow: 0 rem(6) rem(16) rgba(78, 97, 246, 0.4);
    transform: translateY(rem(-2));
  }

  &:active {
    transform: translateY(0);
  }

  // Petit écran
  @include small-only {
    padding: rem(10) rem(18);
    font-size: rem(12);
    box-shadow: 0 rem(2) rem(8) rgba(78, 97, 246, 0.2);
  }

  // Écran moyen
  @include medium-up {
    padding: rem(14) rem(28);
    font-size: rem(15);
    box-shadow: 0 rem(4) rem(12) rgba(78, 97, 246, 0.3);
  }

  // Grand écran
  @include large-up {
    padding: rem(16) rem(32);
    font-size: rem(16);
    box-shadow: 0 rem(6) rem(16) rgba(78, 97, 246, 0.4);
  }
}
</style>
