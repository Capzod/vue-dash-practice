<template>
  <div class="pa-6">

    <!-- HEADER -->
    <div class="d-flex align-center mb-2">
      <v-icon size="32" color="#0078D4" class="mr-3">mdi-view-dashboard-outline</v-icon>
      <div>
        <h1 class="text-h5 font-weight-bold mb-0">EigenSecure Dashboard</h1>
        <p class="text-caption opacity-70">Admin overview, metrics, and system status</p>
      </div>
    </div>

    <v-divider class="mb-5"></v-divider>

    <!-- SECTION 1: KEY METRICS -->
    <v-row dense class="mb-4">
      <v-col cols="12" sm="6" md="3" v-for="m in metrics" :key="m.title">
        <v-card
          elevation="2"
          class="rounded-xl pa-4 d-flex align-center metric-card"
          :style="{ background: m.color, color:'white' }"
        >
          <v-icon size="34" class="mr-3">{{ m.icon }}</v-icon>
          <div>
            <div class="text-h6 font-weight-bold">{{ m.value }}</div>
            <div class="text-body-2">{{ m.title }}</div>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <!-- SECTION 2: SECURITY HEALTH + SYSTEM STATUS -->
    <v-row dense>
      <!-- SECURITY SCORE -->
      <v-col cols="12" md="4">
        <v-card elevation="2" class="rounded-xl pa-4">
          <div class="d-flex align-center mb-2">
            <v-icon size="28" color="#0078D4" class="mr-2">mdi-shield-check-outline</v-icon>
            <span class="font-weight-semibold text-h6">Security Health</span>
          </div>

          <v-progress-linear rounded height="8" :model-value="87" class="mb-3"></v-progress-linear>

          <div class="text-center">
            <div class="text-h4 font-weight-bold" style="color:#0078D4">87%</div>
            <div class="text-body-2 opacity-80 mt-1">System secured and stable</div>
          </div>

          <v-divider class="my-3" />

          <v-list density="compact">
            <v-list-item>
              <template #prepend><v-icon color="#2DCE89">mdi-check-circle</v-icon></template>
              <v-list-item-title>Encryption Module Active</v-list-item-title>
            </v-list-item>
            <v-list-item>
              <template #prepend><v-icon color="#11CDEF">mdi-check-circle</v-icon></template>
              <v-list-item-title>SSO Verified</v-list-item-title>
            </v-list-item>
            <v-list-item>
              <template #prepend><v-icon color="#FB6340">mdi-alert-circle</v-icon></template>
              <v-list-item-title>3 Minor vulnerabilities</v-list-item-title>
            </v-list-item>
          </v-list>
        </v-card>
      </v-col>

      <!-- SYSTEM STATUS -->
      <v-col cols="12" md="8">
        <v-row dense>
          <v-col cols="6" sm="4" md="3" v-for="s in statusCards" :key="s.title">
            <v-card
              elevation="1"
              class="rounded-xl pa-3 status-tile"
              :style="{ background:s.bg }"
            >
              <div class="text-body-2 font-weight-medium">{{ s.title }}</div>
              <div class="text-h6 font-weight-bold" :style="{ color:s.color }">{{ s.value }}</div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>

    <!-- SECTION 3: ACTIVITY LOGS -->
    <v-row dense class="mt-5">
      <!-- Recent Activity -->
      <v-col cols="12" md="6">
        <v-card elevation="2" class="rounded-xl pa-4">
          <div class="d-flex align-center mb-2">
            <v-icon size="28" color="#0078D4" class="mr-2">mdi-history</v-icon>
            <span class="font-weight-semibold text-h6">Recent Activity</span>
          </div>
          <v-divider class="mb-4" />
          <v-list density="compact">
            <v-list-item v-for="act in activity" :key="act.id">
              <template #prepend><v-icon size="20" :style="{color:act.color}">{{ act.icon }}</v-icon></template>
              <v-list-item-title class="text-body-2">{{ act.text }}</v-list-item-title>
              <v-list-item-subtitle class="text-caption opacity-60">{{ act.time }}</v-list-item-subtitle>
            </v-list-item>
          </v-list>
        </v-card>
      </v-col>

      <!-- Quick Insights -->
      <v-col cols="12" md="6">
        <v-card elevation="2" class="rounded-xl pa-4">
          <div class="d-flex align-center mb-2">
            <v-icon size="28" color="#0078D4" class="mr-2">mdi-lightbulb-outline</v-icon>
            <span class="font-weight-semibold text-h6">Quick Insights</span>
          </div>
          <v-divider class="mb-4" />

          <v-row dense>
            <v-col cols="6" v-for="i in insights" :key="i.title">
              <v-card elevation="1" class="rounded-xl pa-3 insight-card" :style="{background:i.bg, color:'white'}">
                <v-icon size="24" class="mb-1">{{ i.icon }}</v-icon>
                <div class="text-body-2 font-weight-bold">{{ i.title }}</div>
                <div class="text-h6">{{ i.value }}</div>
              </v-card>
            </v-col>
          </v-row>

        </v-card>
      </v-col>
    </v-row>

  </div>
</template>

<script setup>
import { ref } from 'vue'

// Metrics for first row
const metrics = ref([
  { title: "Total Users", value: 256, icon: "mdi-account-multiple", color: "#0078D4" },
  { title: "Active Sessions", value: 89, icon: "mdi-clock-outline", color: "#2DCE89" },
  { title: "Resources Live", value: 72, icon: "mdi-folder-outline", color: "#11CDEF" },
  { title: "Critical Alerts", value: 4, icon: "mdi-alert-circle-outline", color: "#FB6340" }
])

// System status mini cards
const statusCards = [
  { title: "API Latency", value: "120ms", color:"#11CDEF", bg:"#e3f2fd" },
  { title: "Uptime", value: "99.98%", color:"#2DCE89", bg:"#e8f5e9" },
  { title: "Disk Usage", value: "58%", color:"#FB6340", bg:"#fff3e0" },
  { title: "Req/Min", value: "1.2k", color:"#5E72E4", bg:"#f3e5f5" },
  { title: "Auth Success", value: "97%", color:"#2DCE89", bg:"#e8f5e9" },
  { title: "Cache Hit", value: "88%", color:"#11CDEF", bg:"#e3f2fd" },
  { title: "Error Rate", value: "0.4%", color:"#F5365C", bg:"#ffebee" },
  { title: "Build Status", value: "Stable", color:"#0078D4", bg:"#e3f2fd" }
]

// Activity logs
const activity = [
  { id:1, icon:"mdi-account-edit", text:"Clark updated profile", time:"11:02 AM", color:"#2DCE89" },
  { id:2, icon:"mdi-folder-plus", text:"Bruce added resource", time:"10:45 AM", color:"#11CDEF" },
  { id:3, icon:"mdi-login", text:"Diana logged in", time:"Yesterday", color:"#0078D4" },
  { id:4, icon:"mdi-alert-circle", text:"API warning detected", time:"09:22 AM", color:"#FB6340" }
]

// Second section insights tiles
const insights = [
  { title:"New Users Today", value:12, icon:"mdi-account-plus", bg:"#0078D4" },
  { title:"Failed Logins", value:2, icon:"mdi-lock-alert", bg:"#F5365C" }
]
</script>

<style scoped>
.metric-card {
  min-height: 90px;
  transition: 0.2s;
}
.metric-card:hover {
  transform: translateY(-4px);
}

.status-tile {
  min-height: 70px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.insight-card {
  min-height: 100px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.insight-card:hover {
  opacity: 0.88;
}
</style>
