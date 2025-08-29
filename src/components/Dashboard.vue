<template>
  <v-container fluid>
    <v-row>
      <!-- Cards de Estatísticas Principais -->
      <v-col
        cols="12"
        md="3"
      >
        <v-card
          class="text-center"
          color="blue-grey lighten-5"
        >
          <v-card-text>
            <v-icon
              size="48"
              color="blue-grey darken-2"
            >
              directions_car
            </v-icon>
            <div class="text-h4 font-weight-bold blue-grey--text text--darken-2">
              {{ stats.naoVendidos }}
            </div>
            <div class="text-subtitle-1">
              Veículos não vendidos
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        md="3"
      >
        <v-card
          class="text-center"
          color="green lighten-5"
        >
          <v-card-text>
            <v-icon
              size="48"
              color="green darken-2"
            >
              trending_up
            </v-icon>
            <div class="text-h4 font-weight-bold green--text text--darken-2">
              {{ stats.ultimaSemana }}
            </div>
            <div class="text-subtitle-1">
              Registrados esta semana
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        md="3"
      >
        <v-card
          class="text-center"
          color="orange lighten-5"
        >
          <v-card-text>
            <v-icon
              size="48"
              color="orange darken-2"
            >
              insights
            </v-icon>
            <div class="text-h4 font-weight-bold orange--text text--darken-2">
              {{ stats.totalVeiculos }}
            </div>
            <div class="text-subtitle-1">
              Total de veículos
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        md="3"
      >
        <v-card
          class="text-center"
          color="purple lighten-5"
        >
          <v-card-text>
            <v-icon
              size="48"
              color="purple darken-2"
            >
              factory
            </v-icon>
            <div class="text-h4 font-weight-bold purple--text text--darken-2">
              {{ stats.totalMarcas }}
            </div>
            <div class="text-subtitle-1">
              Marcas cadastradas
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <!-- Gráficos e Detalhes -->
      <v-col
        cols="12"
        md="6"
      >
        <v-card>
          <v-card-title>
            <v-icon left>
              pie_chart
            </v-icon>
            Distribuição por Década
          </v-card-title>
          <v-card-text>
            <div
              v-for="decada in stats.porDecada"
              :key="decada.decada"
              class="mb-2"
            >
              <div class="d-flex justify-space-between align-center">
                <span class="text-body-1">{{ decada.decada }}</span>
                <v-chip
                  small
                  color="blue-grey"
                  text-color="white"
                >
                  {{ decada.quantidade }} veículos
                </v-chip>
              </div>
              <v-progress-linear
                :value="(decada.quantidade / stats.totalVeiculos) * 100"
                color="blue-grey"
                height="8"
                rounded
                class="mt-1"
              />
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        md="6"
      >
        <v-card>
          <v-card-title>
            <v-icon left>
              bar_chart
            </v-icon>
            Distribuição por Fabricante
          </v-card-title>
          <v-card-text>
            <div
              v-for="fabricante in stats.porFabricante"
              :key="fabricante.marca"
              class="mb-2"
            >
              <div class="d-flex justify-space-between align-center">
                <span class="text-body-1">{{ fabricante.marca }}</span>
                <v-chip
                  small
                  color="green"
                  text-color="white"
                >
                  {{ fabricante.quantidade }} veículos
                </v-chip>
              </div>
              <v-progress-linear
                :value="(fabricante.quantidade / stats.totalVeiculos) * 100"
                color="green"
                height="8"
                rounded
                class="mt-1"
              />
            </div>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import endpoints from '@/common/endpoints'

export default {
  name: 'VehicleDashboard',
  data: () => ({
    stats: {
      naoVendidos: 0,
      ultimaSemana: 0,
      totalVeiculos: 0,
      totalMarcas: 0,
      porDecada: [],
      porFabricante: []
    }
  }),
  created() {
    this.carregarEstatisticas()
  },
  methods: {
    async carregarEstatisticas() {
      try {
        const naoVendidos = await this.$api.list({
          resource: endpoints.VEICULO,
          query: { vendido: false, excluido: false, page_size: 1 }
        })
        this.stats.naoVendidos = naoVendidos.data.count

        const dataLimite = new Date()
        dataLimite.setDate(dataLimite.getDate() - 7)
        const ultimaSemana = await this.$api.list({
          resource: endpoints.VEICULO,
          query: { 
            created__gte: dataLimite.toISOString().split('T')[0],
            page_size: 1 
          }
        })
        this.stats.ultimaSemana = ultimaSemana.data.count

        const totalVeiculos = await this.$api.list({
          resource: endpoints.VEICULO,
          query: { excluido: false, page_size: 1 }
        })
        this.stats.totalVeiculos = totalVeiculos.data.count

        const totalMarcas = await this.$api.list({
          resource: endpoints.MARCA,
          query: { page_size: 1 }
        })
        this.stats.totalMarcas = totalMarcas.data.count

        const porDecada = await this.$api.list({
          resource: endpoints.VEICULO,
          query: { page_size: 1000 }
        })
        this.stats.porDecada = this.calcularPorDecada(porDecada.data.results)

        this.stats.porFabricante = this.calcularPorFabricante(porDecada.data.results)

      } catch (error) {
        console.error('Erro ao carregar estatísticas:', error)
      }
    },
    calcularPorDecada(veiculos) {
      const decadas = {}
      veiculos.forEach(veiculo => {
        if (veiculo.ano) {
          const decada = Math.floor(veiculo.ano / 10) * 10
          const decadaStr = `Década ${decada}`
          decadas[decadaStr] = (decadas[decadaStr] || 0) + 1
        }
      })
      return Object.entries(decadas)
        .map(([decada, quantidade]) => ({ decada, quantidade }))
        .sort((a, b) => b.quantidade - a.quantidade)
        .slice(0, 5) // Top 5 décadas
    },
    calcularPorFabricante(veiculos) {
      const fabricantes = {}
      veiculos.forEach(veiculo => {
        if (veiculo.marca_nome) {
          fabricantes[veiculo.marca_nome] = (fabricantes[veiculo.marca_nome] || 0) + 1
        }
      })
      return Object.entries(fabricantes)
        .map(([marca, quantidade]) => ({ marca, quantidade }))
        .sort((a, b) => b.quantidade - a.quantidade)
        .slice(0, 5)
    }
  }
}
</script>

<style scoped>
.v-card {
  transition: transform 0.2s;
}

.v-card:hover {
  transform: translateY(-2px);
}
</style>
