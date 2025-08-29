<template>
  <v-container fluid>
    <div class="d-flex justify-space-between align-center mb-4">
      <s-pagebar
        page-title="Marcas"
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
            @click="cadastrarMarca"
          >
            <v-icon>add</v-icon>
          </v-btn>
        </template>
        <span>Cadastrar Marca</span>
      </v-tooltip>
    </div>
    <v-card flat>
      <v-card-text>
        <div class="d-flex align-center">
          <div style="max-width: 500px">
            <v-text-field
              v-model="filtro.marca"
              label="Marca"
              class="mr-3"
              @input="transformToUppercase"
            />
          </div>
          <v-btn
            color="blue-grey darken-4 mr-3"
            dark
            @click="getMarcas"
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
          <template #[`item.ativo`]="{ item }">
            <v-icon
              v-if="item.ativo"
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
                    @click="editarMarcas(item)"     
                  >
                    <v-icon class="material-icons-outlined">
                      visibility
                    </v-icon>
                  </v-btn>
                </template>
                <span>Editar Marca</span>
              </v-tooltip>
              <v-tooltip bottom>
                <template #activator="{ on, attrs }">
                  <v-btn
                    v-bind="attrs"
                    icon
                    :disabled="disabledButtons"
                    v-on="on"
                    @click="deletarMarca(item.id)"          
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
import SPagebar from '@/layout/SPagebar.vue'
import ConfirmDialog from '@/components/ConfirmDialog.vue'

export default {
    name: "MarcaList",
    components: { SPagebar, ConfirmDialog },
    props: {
        permissao: Object,
        disabledButtons: Boolean
    },
    data: () => ({
        headers: [
            { text: "Nome", value: "nome" },
            { text: "Ativo", value: "ativo" },
            { text: "Ações", value: "action" },
        ],
        filtro: {
          marca: null,
        },
        totalItems: 0,
        items: [],
        options: {},
        filtroAnterior: {
          marca: null,
        },
        errors: {}
    }),
    watch: {
        options: {
            handler() {
                this.getMarcas();
            },
            deep: true
        },
    },
    methods: {
        async getMarcas() {
            const { sortBy, sortDesc, page, itemsPerPage } = this.options;

            let resetPage = false;
            let ordering = sortBy[0];
            if (sortDesc[0]) {
              ordering = `-${ordering}`;
            }

            if (
              this.filtro.marca !== this.filtroAnterior.marca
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
              search: this.filtro.marca,
          };

            const response = await this.$api.list({
                resource: this.$endpoints.MARCA,
                query: query
            });

            this.items = response.data.results;
            this.totalItems = response.data.count;
        },
        cadastrarMarca() {
          this.$router.push('/marca/cadastrar')
        },
        editarMarca(item) {
          this.$router.push(`/marca/${item.id}`)
        },
        async deletarMarca(marcaId) {
            const res = await this.$refs.confirm.open("Confirmar exclusão", "Tem certeza que deseja excluir esta marca ?");
            if (res) {
                const response = this.$api.destroy({
                    resource: this.$endpoints.MARCA,
                    id: marcaId
                });
                response
                    .then(() => this.getMarcas())
                    .catch(err => {
                    this.$toast.open({
                        message: err,
                        type: "error",
                    });
                });
            }
        },
        limparFiltros() {
          this.filtro = {
            marca: null,
          }
          this.getMarcas()
        },
        transformToUppercase() {
          if (this.filtro.marca) {
            this.filtro.marca = this.filtro.marca.toUpperCase();
          }
        },

    }
}
</script>
