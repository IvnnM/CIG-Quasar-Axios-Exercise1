<template>
  <div class="q-ma-sm q-pa-sm">
    <q-card class="my-card q-mb-sm" elevated>
      <q-card-section>
        <div class="text-h6">{{ selectedUser ? 'Edit User' : 'Add New User' }}</div>
        <div class="text-subtitle2 text-grey-8">
          There are currently {{ Users.length }} users in the system.
        </div>
      </q-card-section>
    </q-card>
    <q-form ref="form" @submit="!selectedUser ? addUser() : updateUser()">
      <div class="row">
        <div class="col">
          <q-input
            filled
            v-model="newUser.name"
            label="Full name *"
            hint="First Name, Last Name and Middle Name"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'Please type something']"
          />
        </div>
      </div>
      <div class="row">
        <div class="col">
          <q-input
            filled
            v-model="newUser.email"
            label="Email *"
            hint="Enter your email address"
            type="email"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'Email is required']"
          />
        </div>
        <div class="col">
          <q-input
            filled
            v-model="newUser.phone"
            label="Phone *"
            hint="Enter your phone number"
            type="tel"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'Phone number is required']"
          />
        </div>
      </div>
      <div class="row">
        <div class="col">
          <q-input
            filled
            v-model="newUser.address.street"
            label="Street *"
            hint="Enter your street name"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'Street is required']"
          />
        </div>
      </div>
      <div class="row">
        <div class="col">
          <q-input
            filled
            v-model="newUser.address.suite"
            label="Suite"
            hint="Enter your suite number (optional)"
            lazy-rules
            :rules="[(val) => !val || val.length > 0 || 'Suite is optional']"
          />
        </div>
        <div class="col">
          <q-input
            filled
            v-model="newUser.address.city"
            label="City *"
            hint="Enter your city"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'City is required']"
          />
        </div>
        <div class="col">
          <q-input
            filled
            v-model="newUser.address.zipcode"
            label="Zipcode *"
            hint="Enter your zipcode"
            lazy-rules
            :rules="[(val) => (val && val.length > 0) || 'Zipcode is required']"
          />
        </div>
      </div>

      <div class="row q-mt-md">
        <q-btn label="Add User" color="primary" type="submit" class="full-width" />
      </div>
    </q-form>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { Users } from '../composables/Users'
import { useRoute } from 'vue-router'

const route = useRoute()
const selectedUser = ref(null)
const newUser = ref({
  name: '',
  email: '',
  phone: '',
  address: {
    street: '',
    suite: '',
    city: '',
    zipcode: '',
  },
})

watch(
  () => selectedUser.value,
  (newUserData) => {
    if (newUserData) {
      newUser.value = { ...newUserData }
    }
  },
)

// Find user by ID from Users array
const findUserById = (id) => {
  return Users.value.find((u) => u.id === parseInt(id))
}

// Populate form with user data
const populateForm = (userData) => {
  if (userData) {
    newUser.value = {
      name: userData.name || '',
      email: userData.email || '',
      phone: userData.phone || '',
      address: {
        street: userData.address?.street || '',
        suite: userData.address?.suite || '',
        city: userData.address?.city || '',
        zipcode: userData.address?.zipcode || '',
      },
    }
  }
}

onMounted(() => {
  // Get user ID from query parameters
  const userId = route.query.id
  if (userId) {
    const userData = findUserById(userId)
    if (userData) {
      selectedUser.value = userData
      populateForm(userData)
    }
  }
})

// add new user
const addUser = () => {
  const user = {
    id: Users.value.length + 1,
    ...newUser.value,
  }
  Users.value.push(user)

  // Clear form after adding user
  resetForm()
}

// Update existing user
const updateUser = () => {
  if (selectedUser.value) {
    // Find the user in the Users array
    const updatedUser = { ...selectedUser.value, ...newUser.value }
    const userIndex = Users.value.findIndex((u) => u.id === updatedUser.id)
    if (userIndex !== -1) {
      // Update the user in the Users array
      Users.value[userIndex] = updatedUser
    }
  }

  // Clear form after update
  resetForm()
}

// Reset form data
const resetForm = () => {
  newUser.value = {
    name: '',
    email: '',
    phone: '',
    address: {
      street: '',
      suite: '',
      city: '',
      zipcode: '',
    },
  }
}
</script>

<style scoped>
.q-input {
  margin-bottom: 16px;
}
.col {
  margin: 5px;
}
</style>
