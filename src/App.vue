<template>
  <div id="app">
    <h1>Site de Cuisine</h1>
    
    <div class="button-container">
      <h2>Boutons Responsive</h2>
      
      <ButtonGeneric 
        variant="primary" 
        label="Bouton Primaire" 
        @click="handlePrimaryClick" 
      />
      
      <ButtonGeneric 
        variant="secondary" 
        label="Bouton Secondaire" 
        @click="handleSecondaryClick" 
      />
      
      <ButtonGeneric 
        variant="tertiary" 
        label="Bouton Tertiary" 
        @click="handleTertiaryClick" 
      />
    </div>
  </div>
</template>

<script lang="ts">
import ButtonGeneric from './components/ButtonGeneric.vue'

export default {
  name: 'App',
  components: {
    ButtonGeneric
  },
  methods: {
    handlePrimaryClick() {
      console.log('Bouton primaire cliqué!')
      alert('Bouton primaire cliqué!')
    },
    handleSecondaryClick() {
      console.log('Bouton secondaire cliqué!')
      alert('Bouton secondaire cliqué!')
    },
    handleTertiaryClick() {
      console.log('Bouton tertiary cliqué!')
      alert('Bouton tertiary cliqué!')
    }
  }
}
</script>

<style lang="scss">
@use './scss/foundations/variables' as *;
@use './scss/foundations/functions' as *;

body {
  margin: 0;
  padding: rem(20);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #f5f5f5;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  font-size: rem(32);
  padding: rem(20);
  text-align: center;
  color: white;
  background-color: $primary-color;
  margin-bottom: rem(20);
  border-radius: rem(8);
}

h2 {
  font-size: rem(24);
  color: $secondary-color;
  margin-top: rem(30);
  margin-bottom: rem(20);
}

.button-container {
  display: flex;
  flex-wrap: wrap;
  gap: rem(16);
  padding: rem(20);
  background-color: white;
  border-radius: rem(8);
  box-shadow: 0 rem(2) rem(8) rgba(0, 0, 0, 0.1);
}
</style>
