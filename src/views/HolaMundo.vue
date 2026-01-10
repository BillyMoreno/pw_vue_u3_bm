<template>
  <h1>hello</h1>
  <h2>Consultar los datos del estudiante: </h2>
  <h3>{{ idEstudiante }}</h3>
  <button @click="identificarId">IdentificarID</button>
</template>

<script>

export default {
  data() {
    return {
      idEstudiante: null
    };
  },
  created() {
    console.log(this.$route);

    console.log(this.$route.params.anio);
    console.log(this.$route.params.mes);
    console.log(this.$route.params.dia);

  },

  methods: {
    identificarId() {
      this.idEstudiante = this.$route.params.id;

    },
  }

};
</script>

<style></style>
