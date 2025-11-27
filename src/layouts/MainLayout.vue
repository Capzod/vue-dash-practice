<template>
  <v-app>
    <Topbar @toggle-drawer="toggleSidebarRail" @toggle-notify="toggleNotifyDrawer" />

    <!-- LEFT SIDEBAR RAIL -->
    <v-navigation-drawer
      v-model="drawer"
      :rail="isRail"
      permanent
      app
      width="260"
      class="main-sidebar"
      @mouseenter="handleExpand"
      @mouseleave="handleCollapse"
    >
      <Sidebar :isRail="isRail" :pinned="pinned" @toggle-pin="togglePin"/>
    </v-navigation-drawer>

    <!-- RIGHT NOTIFICATION DRAWER -->
    <v-navigation-drawer v-model="notifyDrawer" location="right" temporary width="360">
      <div class="px-4 py-3 font-weight-medium">Notifications</div>
      <v-divider />
      <v-list>
        <v-list-item
          v-for="n in notifications"
          :key="n.id"
          @click="markAsRead(n.id)"
        >
          <template #prepend>
            <v-icon :style="{ opacity:n.read?0.5:1 }">mdi-bell-outline</v-icon>
          </template>
          <v-list-item-title>{{ n.title }}</v-list-item-title>
          <v-list-item-subtitle>{{ n.time }}</v-list-item-subtitle>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- MAIN CONTENT -->
    <v-main class="portal-main">
      <v-container fluid><router-view /></v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'
import Topbar from './Topbar.vue'
import Sidebar from './Sidebar.vue'
import bus from '../styles/eventBus'

// ✅ Shared sidebar state
const drawer = ref(true)
const isRail = ref(true)
const pinned = ref(false)

// ✅ Shared notifications state
const notifyDrawer = ref(false)
const notifications = ref([])
const hasUnread = ref(false)  // optional if you show badge on bell later

// Hover logic expands SAME drawer
const handleExpand = () => {
  if (!pinned.value) isRail.value = false
}
const handleCollapse = () => {
  if (!pinned.value) isRail.value = true
}

// Pin logic
const togglePin = () => {
  pinned.value = !pinned.value
  isRail.value = pinned.value ? false : true
}

// Notification listener
bus.on('user-action', (payload) => {
  notifications.value.unshift({ id: Date.now(), ...payload, read:false })
  hasUnread.value = true
})

// Drawer open = seen
const toggleNotifyDrawer = () => {
  notifyDrawer.value = !notifyDrawer.value
  if (notifyDrawer.value) {
    hasUnread.value = false // clear red badge if used on bell icon
  }
}

// Each item click = mark read
const markAsRead = (id) => {
  const n = notifications.value.find(n => n.id === id)
  if (n) n.read = true
}

// Hamburger flips rail but never hides sidebar
const toggleSidebarRail = () => {
  isRail.value = !isRail.value
}
</script>

<style scoped>
.portalm-main {
  background:#f3f3f3;
}
</style>
