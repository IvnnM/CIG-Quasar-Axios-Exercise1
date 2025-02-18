<template>
  <router-view />
</template>

<script setup>
import { onMounted } from 'vue'
import axios from 'axios'
import { Users } from './composables/Users'

// Fetch users from API
const getUsers = async () => {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/users')
    Users.value = response.data
  } catch (error) {
    console.error('Error fetching users:', error)
  }
}
onMounted(getUsers)
</script>
