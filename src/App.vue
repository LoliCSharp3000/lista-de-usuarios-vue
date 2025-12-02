<template>
  <div>
    <input type="text" placeholder="Pon tu nombre" v-model="input">
    <button type="button" @click="mandar(user)">mandar</button> 
    <p v-if="user !== ''">{{ mensaje }}</p>
    <button type="button" @click="agregar">Agregar Usuario</button>
    <ul>
      <li v-for="items in lista" :key="items">{{ items }}</li> 
    </ul>
    <input type="text" placeholder="Pon a que usuario quieres elminar" v-model="usueli">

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
        }
      },
      eliminar(){
        if(this.user == this.usueli){
          this.lista.Vue.delete(this.user); //ver si funciona
        }
      }
    }
  }
</script>