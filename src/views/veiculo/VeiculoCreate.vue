<template>
  <v-container fluid>
    <s-pagebar
      page-title="Incluir veículo"
      :breadcrumbs="breadcrumbs"
    />
    <v-card flat>
      <v-card-text>
        <v-row dense>
          <v-col
            cols="12"
            sm="12"
            md="1"
          >
            <v-text-field
              v-model="veiculo.veiculo"
              label="Veiculo"
              class="required"
              :error-messages="errors.veiculo"
              @input="transformToUppercase"
            />
          </v-col>
          <v-col
            cols="12"
            sm="12"
            md="3"
          >
            <v-text-field
              v-model="veiculo.cor"
              label="Cor"
              class="required"
              :error-messages="errors.cor"
              @input="transformToUppercase"
            />
          </v-col>
          <v-col
            cols="12"
            sm="12"
            md="1"
          >
            <v-text-field
              v-model="veiculo.ano"
              v-mask="'####'"
              label="Ano Fabricação"
              class="required"
              :error-messages="errors.ano"
            />
          </v-col>
          <v-col
            cols="12"
            sm="12"
            md="2"
          >
            <v-autocomplete
              v-model="veiculo.marca"
              :items="marcas"
              item-text="nome"
              item-value="id"
              label="Marca"
              class="required"
              :error-messages="errors.marca"
            />
          </v-col>
          <v-col
            cols="12"
            sm="12"
            md="1"
          >
            <v-text-field
              v-model="veiculo.descricao"
              label="Descrição"
              :error-messages="errors.descricao"
              @input="transformToUppercase"
            />
          </v-col>
          <v-col
            cols="12"
            sm="12"
          >
            <v-switch
              v-model="veiculo.vendido"
              label="Veiculo Vendido"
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
      <prompt-dialog ref="prompt" />
    </v-card>
  </v-container>
</template>

<script>
import SPagebar from '@/layout/SPagebar.vue'
import PromptDialog from '@/components/PromptDialog.vue'

export default {
  name: 'VeiculoCreate',
  components: { SPagebar, PromptDialog },
  data: () => ({
    breadcrumbs: [
      {
        'text': 'Veiculo',
        'to': '/veiculo',
        'exact': true
      },
      {
        'text': 'Detalhes',
        'disabled': true
      },
      {
        'text': 'Incluir veiculo',
        'disabled': true
      }
    ],
    veiculo: {},
    errors: {},
    marcas: [],
  }),
  created() {
    this.getMarcas()
  },
  methods: {
    transformToUppercase() {
      if (this.veiculo.veiculo) {
        this.veiculo.veiculo = this.veiculo.veiculo.toUpperCase();
      }
      if (this.veiculo.cor) {
        this.veiculo.cor = this.veiculo.cor.toUpperCase();
      }
      if (this.veiculo.descricao) {
        this.veiculo.descricao = this.veiculo.descricao.toUpperCase();
      }
    },
    async getMarcas() {
      try {
        const response = await this.$api.list({
          resource: this.$endpoints.MARCA,
          query: { page_size: 1000 }
        })
        this.marcas = response.data.results
      } catch (error) {
        this.$toast.open({
          message: 'Erro ao carregar marcas',
          type: 'error'
        })
      }
    },
    async salvar() { 
      const response = this.$api.create({
        resource: this.$endpoints.VEICULO,
        data: this.veiculo,
      })
      response
        .then(()=>{
          this.$toast.open({
              message: 'Veiculo criado com sucesso',
              type: 'success',
          })
          this.$router.back()
        })
        .catch(error=>{
          this.errors = this.handleError(error)
        })
    }
  }
}
</script>

<style>
.required label::after {
    content: "*";
    color: red;
}
</style>