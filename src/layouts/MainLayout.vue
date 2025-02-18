<template>
  <q-layout view="lHh Lpr lFf">
    <q-header class="bg-primary" elevated>
      <q-toolbar>
        <q-btn flat dense round icon="menu" aria-label="Menu" @click="toggleLeftDrawer" />

        <q-toolbar-title class="absolute-center">
          <q-icon name="people" size="md"></q-icon> User Management System
        </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-drawer class="bg-primary" v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item-label class="text-white" header> Navigation </q-item-label>

        <NavLink v-for="link in NavLinks" :key="link.title" v-bind="link" />
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import NavLink from 'components/NavLink.vue'

const NavLinks = [
  {
    title: 'List of Users',
    icon: 'people',
    link: '/',
  },
  {
    title: 'Add User',
    icon: 'person_add',
    link: '/AddUsers',
  },
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
