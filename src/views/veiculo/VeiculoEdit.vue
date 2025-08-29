<template>
  <v-container fluid>
    <s-pagebar
      page-title="Editar Veículo"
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
              label="Veículo"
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
              label="Veículo Vendido"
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
  name: 'VeiculoEdit',
  components: { SPagebar, PromptDialog },
  data: () => ({
    breadcrumbs: [
      {
        'text': 'Veículos',
        'to': '/veiculo',
        'exact': true
      },
      {
        'text': 'Editar',
        'disabled': true
      }
    ],
    veiculo: {},
    errors: {},
    marcas: []
  }),
  created() {
    this.getMarcas()
    this.getVeiculo(this.$route.params.id)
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
    async getVeiculo(id) {
      const response = await this.$api.get({
        resource: this.$endpoints.VEICULO,
        id: id
      })
      this.veiculo = response.data
    },
    async salvar() {
      try {
        await this.$api.update({
          resource: this.$endpoints.VEICULO,
          id: this.veiculo.id,
          data: this.veiculo
        })
        
        this.$toast.open({
          message: 'Veículo atualizado com sucesso',
          type: 'success'
        })
        
        this.$router.push('/veiculo')
      } catch (error) {
        this.errors = this.handleError(error)
      }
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