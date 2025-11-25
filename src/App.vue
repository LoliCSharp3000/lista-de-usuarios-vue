<template>
  <div>
    <input type="text" placeholder="Pon tu nombre" v-model="user">
    <button type="button">mandar</button> // ver si esta bien
  </div>
</template>

<style>

</style>

<script>
  export default {
    data() {
      return {
        user: ''
      }
    },
  }
</script>