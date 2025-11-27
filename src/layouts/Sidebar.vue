<template>
  <div class="sidebar-inner">
    <!-- LOGO + PIN -->
    <div class="d-flex align-center pa-3">
      <v-icon size="26" class="mr-2">mdi-book-open-outline</v-icon>
      <span v-if="!isRail" class="logo-text">EigenSecure</span>

      <v-btn icon variant="text" class="pin-btn" @click="$emit('toggle-pin')">
        <v-icon>{{ pinned ? 'mdi-pin-off-outline' : 'mdi-pin-outline' }}</v-icon>
      </v-btn>
    </div>

    <v-divider />

    <!-- MENU -->
    <v-list density="comfortable" nav class="mt-2">
      <v-list-item
        v-for="item in menu"
        :key="item.label"
        :to="item.route"
        link
        class="menu-item"
      >
        <template #prepend>
          <v-icon size="23">{{ item.icon }}</v-icon>
        </template>
        <v-list-item-title v-if="!isRail">{{ item.label }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </div>
</template>

<script setup>
const props = defineProps({
  isRail: { type: Boolean, default: true },
  pinned: { type: Boolean, default: false }
})

const menu = [
  { label: 'Dashboard', icon: 'mdi-home-outline', route: '/' },
  { label: 'Users', icon: 'mdi-account-group-outline', route: '/users' },
  { label: 'Groups', icon: 'mdi-account-multiple-outline', route: '/groups' },
  { label: 'Resources', icon: 'mdi-folder-outline', route: '/resources' }
]

const emit = defineEmits(['toggle-pin'])
</script>

<style scoped>
/* keep your visual style */
.sidebar-inner {
  height: 100%;
  background: #ffffff;
  color: #000;
}

.logo-text {
  font-size: 15px;
  font-weight: 600;
  color: #000;
}

.pin-btn {
  margin-left: auto;
}

.menu-item {
  border-radius: 10px;
  margin: 2px 2.5px;
  transition: 0.2s;
}

.menu-item:hover {
  background: #f9f6f6;
}

.menu-item :deep(.v-icon),
.menu-item :deep(.v-list-item-title) {
  color: #000 !important;
}
</style>
