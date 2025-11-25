<template>
  <button :class="['btn-generic', `btn-${variant}`]" @click="handleClick">
    <slot>{{ label }}</slot>
  </button>
</template>

<script>
export default {
  name: 'ButtonGeneric',
  props: {
    label: {
      type: String,
      default: 'Bouton'
    },
    variant: {
      type: String,
      default: 'primary',
      validator: (value) => ['primary', 'secondary', 'tertiary'].includes(value)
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

.btn-generic {
  font-weight: 600;
  border-radius: rem(6);
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: rem(1);

  // Variant Primary
  &.btn-primary {
    padding: rem(12) rem(24);
    font-size: rem(14);
    border: none;
    background-color: $primary-color;
    color: white;

    &:hover {
      background-color: $secondary-color;
      transform: translateY(rem(-2));
    }

    &:active {
      transform: translateY(0);
    }

    @include small-only {
      padding: rem(10) rem(18);
      font-size: rem(12);
    }

    @include medium-up {
      padding: rem(14) rem(28);
      font-size: rem(15);
    }

    @include large-up {
      padding: rem(16) rem(32);
      font-size: rem(16);
    }
  }

  // Variant Secondary
  &.btn-secondary {
    padding: rem(12) rem(24);
    font-size: rem(14);
    border: rem(2) solid $secondary-color;
    background-color: transparent;
    color: $secondary-color;

    &:hover {
      background-color: $secondary-color;
      color: white;
      transform: translateY(rem(-2));
    }

    &:active {
      transform: translateY(0);
    }

    @include small-only {
      padding: rem(10) rem(18);
      font-size: rem(12);
      border-width: rem(1.5);
    }

    @include medium-up {
      padding: rem(14) rem(28);
      font-size: rem(15);
      border-width: rem(2);
    }

    @include large-up {
      padding: rem(16) rem(32);
      font-size: rem(16);
      border-width: rem(2);
    }
  }

  // Variant Tertiary
  &.btn-tertiary {
    padding: rem(12) rem(24);
    font-size: rem(14);
    border: none;
    background: linear-gradient(135deg, $primary-color, $secondary-color);
    color: white;
    box-shadow: 0 rem(4) rem(12) rgba(78, 97, 246, 0.3);

    &:hover {
      box-shadow: 0 rem(6) rem(16) rgba(78, 97, 246, 0.4);
      transform: translateY(rem(-2));
    }

    &:active {
      transform: translateY(0);
    }

    @include small-only {
      padding: rem(10) rem(18);
      font-size: rem(12);
      box-shadow: 0 rem(2) rem(8) rgba(78, 97, 246, 0.2);
    }

    @include medium-up {
      padding: rem(14) rem(28);
      font-size: rem(15);
      box-shadow: 0 rem(4) rem(12) rgba(78, 97, 246, 0.3);
    }

    @include large-up {
      padding: rem(16) rem(32);
      font-size: rem(16);
      box-shadow: 0 rem(6) rem(16) rgba(78, 97, 246, 0.4);
    }
  }
}
</style>
