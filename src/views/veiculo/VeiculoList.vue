<template>
  <v-container fluid>
    <div class="d-flex justify-space-between align-center mb-4">
      <s-pagebar
        page-title="Veiculos"
      />
      <v-tooltip bottom>
        <template #activator="{ on, attrs }">
          <v-btn
            v-bind="attrs"
            color="blue-grey darken-4"
            dark
            fab
            small
            v-on="on"
            @click="cadastrarVeiculo"
          >
            <v-icon>add</v-icon>
          </v-btn>
        </template>
        <span>Cadastrar Veículo</span>
      </v-tooltip>
    </div>
    <v-card flat>
      <v-card-text>
        <div class="d-flex align-center">
          <div style="max-width: 500px">
            <v-text-field
              v-model="filtro.veiculo"
              label="Buscar veículos..."
              class="mr-3"
              @input="transformToUppercase"
              @keyup.enter="getVeiculos"
            />
          </div>
          <v-btn
            color="blue-grey darken-4 mr-3"
            dark
            @click="getVeiculos"
          >
            <v-icon>search</v-icon>
            Pesquisar
          </v-btn>
          <v-btn
            outlined
            color="blue-grey darken-4"
            @click="limparFiltros"
          >
            Limpar filtros
          </v-btn>
        </div>
        <v-data-table
          :headers="headers"
          :items="items"
          :options.sync="options"
          :server-items-length="totalItems"
          :items-per-page="10"
          :footer-props="{
            'items-per-page-options': [10, 20, 30]
          }"
        >
          <template #[`item.marca`]="{ item }">
            <span v-if="item.marca_nome">{{ item.marca_nome }}</span>
          </template>
          <template #[`item.vendido`]="{ item }">
            <v-icon
              v-if="item.vendido"
              color="green"
            >
              check_circle
            </v-icon>
            <v-icon
              v-else
              color="red"
            >
              cancel
            </v-icon>
          </template>
          <template #[`item.action`]="{ item }">
            <v-toolbar-items>
              <v-tooltip bottom>
                <template #activator="{ on, attrs }">
                  <v-btn
                    v-bind="attrs"
                    icon
                    :disabled="disabledButtons"
                    v-on="on"
                    @click="editarVeiculo(item)"           
                  >
                    <v-icon class="material-icons-outlined">
                      visibility
                    </v-icon>
                  </v-btn>
                </template>
                <span>Editar</span>
              </v-tooltip>
              <v-tooltip bottom>
                <template #activator="{ on, attrs }">
                  <v-btn
                    v-bind="attrs"
                    icon
                    :disabled="disabledButtons"
                    v-on="on"
                    @click="deletarVeiculo(item.id)"          
                  >
                    <v-icon class="material-icons-outlined">
                      delete
                    </v-icon>
                  </v-btn>
                </template>
                <span>Deletar</span>
              </v-tooltip>
            </v-toolbar-items>
          </template>
        </v-data-table>
        <ConfirmDialog ref="confirm" />
      </v-card-text>
    </v-card>
  </v-container>
</template>

<script>
import ConfirmDialog from '@/components/ConfirmDialog.vue'
import SPagebar from '@/layout/SPagebar.vue'

export default {
    name: "VeiculoList",
    components: { ConfirmDialog, SPagebar },
    props: {
        permissao: Object,
        disabledButtons: Boolean
    },
    data: () => ({
        headers: [
            { text: "Veículo", value: "veiculo" },
            { text: "Ano Fabricação", value: "ano" },
            { text: "Cor", value: "cor" },
            { text: "Marca", value: "marca" },
            { text: "Vendido", value: "vendido" },
            { text: "Descrição", value: "descricao" },
            { text: "Ações", value: "action" },
        ],
        totalItems: 0,
        items: [],
        options: {},
        placa:{},
        filtro: {
          veiculo: null,
        },
        filtroAnterior: {
          veiculo: null,
        },
    }),
    watch: {
        options: {
            handler() {
                this.getVeiculos();
            },
            deep: true
        },
    },
    methods: {
      async getVeiculos() { 
        const { sortBy, sortDesc, page, itemsPerPage } = this.options   
        let resetPage = false;
        let ordering = sortBy[0];
        if (sortDesc[0]) {
          ordering = `-${ordering}`;
        }

        if (
          this.filtro.veiculo !== this.filtroAnterior.veiculo
        ) {
          resetPage = true;
          this.options.page = 1;
          this.filtroAnterior = { ...this.filtro };
        }
        
        ordering = `${sortDesc && sortDesc[0] ? '-' : ''}${sortBy}`;
        
        const query = {
          page: resetPage ? 1 : page,
          page_size: itemsPerPage,
          ordering: ordering,
          search: this.filtro.veiculo,
          excluido: false, // Filtra apenas veículos não excluídos
        }
        const response = await this.$api.list({
            resource: this.$endpoints.VEICULO,
            query: query
        });
        this.items = response.data.results;
        this.totalItems = response.data.count;
      },
      transformToUppercase() {
        if (this.filtro.veiculo) {
          this.filtro.veiculo = this.filtro.veiculo.toUpperCase();
        }
      },
      async cadastrarVeiculo() {
          this.$router.push('/veiculo/cadastrar')
      },
      async editarVeiculo(item) {
          this.$router.push(`/veiculo/${item.id}`)
      },
      async deletarVeiculo(veiculoId) {
        const res = await this.$refs.confirm.open("Confirmar exclusão", "Tem certeza que deseja excluir este veiculo?");
        if (res) {
          try {
            await this.$api.destroy({
              resource: this.$endpoints.VEICULO,
              id: veiculoId,
              data: {
                excluido: true
              }
            });
            await this.getVeiculos();
            this.$toast.open({
              message: "Veículo excluído com sucesso!",
              type: "success",
            });
          } catch (err) {
            console.error('Erro ao excluir veículo:', err);
            this.$toast.open({
              message: err.response?.data?.message || "Erro ao excluir veículo",
              type: "error",
            });
          }
        }
      },
      limparFiltros() {
        this.filtro = {
          placa: null,
        }
        this.getVeiculos()
      }
    }
}
</script>