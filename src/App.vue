<template>
  <div>
    <input type="text" placeholder="Pon tu nombre" v-model="input">
    <button type="button" @click="mandar">mandar</button> 
    <p v-if="user !== ''">{{ mensaje }}</p>
    <button type="button" @click="agregar">Agregar Usuario</button>
    <ul>
      <li v-for="item in lista" :key="item">{{ items }}</li> 
    </ul>
    <input type="text" placeholder="Pon a que usuario quieres elminar" v-model="usueli">
    <button type="button" @click="eliminar">Eliminar</button>
  </div>
</template>

<style>

</style>

<script>
  export default {
    data() {
      return {
        input: '',
        user: '',
        mensaje: '',
        usueli: '',
        lista:[]
      }
    },
    methods:{
      mandar(){
        this.user = this.input;
        this.mensaje = "Hola " + this.user;
      },
      agregar(){
        if(this.user !== ''){
          this.lista.push(this.user);
          this.input = '';
          this.user = '';
        }
      },
      eliminar(){
        this.lista = this.lista.filter(item => item !== this.usueli);
        this.usueli = '';
      }
    }
  }
</script>