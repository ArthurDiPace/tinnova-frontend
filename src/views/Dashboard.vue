<template>
  <v-container fluid>
    <s-pagebar
      page-title="Dashboard"
      :breadcrumbs="breadcrumbs"
    />
    <VehicleDashboard />
  </v-container>
</template>

<script>
import SPagebar from '@/layout/SPagebar.vue'
import VehicleDashboard from '@/components/Dashboard.vue'

export default {
  name: 'DashboardPage',
  components: { SPagebar, VehicleDashboard },
  data: () => ({
    breadcrumbs: [
      {
        'text': 'Dashboard',
        'disabled': true
      }
    ]
  })
}
</script>
