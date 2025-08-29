<template>
  <v-container fluid>
    <s-pagebar
      page-title="Cadastrar Marca"
      :breadcrumbs="breadcrumbs"
    />
    <v-card flat>
      <v-card-text>
        <v-row dense>
          <v-col
            cols="12"
            md="6"
            sm="12"
          >
            <v-text-field
              v-model="marca.nome"
              label="Nome da Marca"
              class="required"
              :error-messages="errors.nome"
              @input="transformToUppercase"
            />
          </v-col>
          <v-col
            cols="12"
            md="6"
            sm="12"
          >
            <v-switch
              v-model="marca.ativo"
              label="Ativa"
              :true-value="true"
              :false-value="false"
            />
          </v-col>
        </v-row>
      </v-card-text>
      <v-card-actions>
        <v-spacer />
        <v-btn
          outlined
          color="blue-grey darken-4"
          @click="$router.back()"
        >
          Voltar
        </v-btn>
        <v-btn
          color="blue-grey darken-4"
          dark
          @click="salvar"
        >
          Salvar
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script>
import SPagebar from '@/layout/SPagebar.vue'
export default {
  name: 'MarcaCreate',
  components: { SPagebar },
  data: () => ({
    breadcrumbs: [
      {
        'text': 'Marcas',
        'to': '/marca',
        'exact': true
      },
      {
        'text': 'Cadastrar',
        'disabled': true
      }
    ],
    marca: {
      nome: '',
      ativo: true
    },
    errors: {}
  }),
  methods: {
    transformToUppercase() {
      if (this.marca.nome) {
        this.marca.nome = this.marca.nome.toUpperCase();
      }
    },
    async salvar() {
      try {
        await this.$api.create({
          resource: this.$endpoints.MARCA,
          data: this.marca
        })
        
        this.$toast.open({
          message: 'Marca criada com sucesso',
          type: 'success'
        })
        
        this.$router.push('/marca')
      } catch (error) {
        this.errors = this.handleError(error)
      }
    }
  }
}
</script>