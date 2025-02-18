<template>
  <div class="q-ma-sm q-pa-sm">
    <q-card class="my-card q-mb-sm" elevated>
      <q-card-section>
        <div class="text-h6">List of Users</div>
        <div class="text-subtitle2 text-grey-8">
          There are currently {{ Users.length }} users in the system.
        </div>
      </q-card-section>
    </q-card>

    <q-list border-b separator>
      <q-item v-for="user in Users" :key="user.id">
        <q-item-section>
          <q-item-label>{{ user.name }}</q-item-label>
          <q-item-label caption>{{ user.email }} | {{ user.phone }}</q-item-label>
          <q-item-label caption>
            {{ user.address.street }}, {{ user.address.suite }}, {{ user.address.city }},
            {{ user.address.zipcode }}
          </q-item-label>
        </q-item-section>
        <q-item-section side>
          <q-btn
            @click.stop="toggleDialog(user, 'update')"
            class="glossy"
            round
            color="warning"
            icon="edit"
          />
        </q-item-section>
        <q-item-section side>
          <q-btn
            @click.stop="toggleDialog(user, 'delete')"
            class="glossy"
            round
            color="negative"
            icon="delete"
          />
        </q-item-section>
      </q-item>
    </q-list>
  </div>

  <q-dialog v-model="showDialog" persistent>
    <q-card>
      <q-card-section class="row items-center">
        <div v-if="update" class="q-ml-sm">
          Are you sure you want to update
          <span class="text-bold">"{{ user.name }}"</span>?
        </div>
        <div v-else class="q-ml-sm">
          Are you sure you want to delete
          <span class="text-bold">"{{ user.name }}"</span>?
        </div>
      </q-card-section>

      <q-card-actions align="right">
        <q-btn flat label="Cancel" color="primary" v-close-popup />

        <q-btn
          v-if="update"
          @click="goToAddUserPage(user)"
          flat
          label="Yes"
          color="primary"
          v-close-popup
        />
        <q-btn v-else @click="deleteUser(user)" flat label="Yes" color="negative" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script setup>
import axios from 'axios'
import { ref } from 'vue'
import { Users } from '../composables/Users'
import { useRouter } from 'vue-router'

const router = useRouter()

const goToAddUserPage = (user) => {
  router.push({
    name: 'AddUserPage',
    query: { id: user.id },
  })
}
let showDialog = ref(false)
let update = ref(false)
let user = ref(null)

const toggleDialog = (selectedUser, status) => {
  user.value = selectedUser
  if (status === 'update') {
    update.value = true
    showDialog.value = true
  } else if (status === 'delete') {
    update.value = false
    showDialog.value = true
  }
}

// Delete user from the API
const deleteUser = async () => {
  if (user.value) {
    try {
      await axios.delete(`https://jsonplaceholder.typicode.com/users/${user.value.id}`)

      // Remove user from the Users array in state
      const index = Users.value.findIndex((u) => u.id === user.value.id)
      if (index !== -1) {
        Users.value.splice(index, 1)
        console.log(`${user.value.name} has been deleted.`)
      }

      // Clear the user and close the dialog
      user.value = null
      showDialog.value = false
    } catch (error) {
      console.error('Error deleting user:', error)
    }
  }
}
</script>
