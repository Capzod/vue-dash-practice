<template>
  <v-app-bar flat height="50" class="portal-topbar">
    <!-- LEFT: HAMBURGER (optional) -->
    <v-btn icon variant="text" @click="$emit('toggle-drawer')">
      <v-icon color="white">mdi-menu</v-icon>
    </v-btn>

    <div class="brand-wrapper">
      <v-icon size="26" class="mr-2" style="color: aliceblue;">mdi-account-circle-outline</v-icon>
      <div>
        <div class="brand-title" style="color: aliceblue;">EigenSecure</div>
        <div class="brand-subtitle" style="color: aliceblue;">Admin Console</div>
      </div>
    </div>

    <v-spacer />

    <!-- RIGHT: NOTIFICATION BELL -->
    <v-btn icon variant="text" @click="$emit('toggle-notify')">
  <v-icon color="white">mdi-bell-outline</v-icon>
</v-btn>


    <!-- SETTINGS -->
    <v-btn icon variant="text" @click="router.push('/settings')">
      <v-icon color="white">mdi-cog-outline</v-icon>
    </v-btn>

    <!-- AVATAR -->
    <v-avatar size="30" class="ml-3">
      <img src="https://avatars.githubusercontent.com/u/9919?v=4" alt="profile" />
    </v-avatar>
  </v-app-bar>
</template>

<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()
const emit = defineEmits(['toggle-drawer', 'toggle-notify'])
</script>

<style scoped>
.portal-topbar {
  background: #0078d4 !important;
  color: white;
}
.brand-wrapper {
  display: flex;
  align-items: center;
  margin-left: 16px;
}
.brand-title {
  font-size: 15px;
  font-weight: 600;
}
.brand-subtitle {
  font-size: 12px;
  opacity: 0.85;
}
</style>
