<template>
  <v-toolbar
    flat
    style="overflow-x:auto; white-space: nowrap;"
  >
    <v-btn
      text
      to="/"
    >
      <v-icon class="material-icons-outlined mr-2">
        dashboard
      </v-icon>
      Dashboard
    </v-btn>
    <v-btn
      text
      to="/veiculo"
    >
      <v-icon class="material-icons-outlined mr-2">
        directions_car
      </v-icon>
      Veículos
    </v-btn>
    <v-btn
      text
      to="/marca"
    >
      <v-icon class="material-icons-outlined mr-2">
        factory
      </v-icon>
      Marcas
    </v-btn>
  </v-toolbar>
</template>


<script>
export default {
    name: 'SToolbar'
}
</script>

<style lang="scss" scoped>
.v-btn {
  text-transform: none;
  letter-spacing: 0;
  font-weight: 400;
}
</style>