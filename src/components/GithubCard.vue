<script setup lang="ts">
import { ref } from 'vue'
const props = defineProps({
  username: { type: String, required: true },
})
const user = ref()
fetch(`https://api.github.com/users/${props.username}`).then(async (res) => {
  const data = await res.json()
  user.value = data
})
</script>

<template>
  <div v-if="user" class="card card-side bg-base-100 shadow-sm m-5">
  <figure class="w-40 h-40 flex-shrink-0">
    <img
  :src="user.avatar_url"
  alt="GitHub Avatar"
  class="w-32 h-32 object-cover rounded-full ring-4 ring-blue-500 shadow-md"
/>
  </figure>
  <div class="card-body">
    <h2 class="card-title">{{ user.name }}</h2>
    <p>
      <strong>Bio: </strong>{{ user.bio }}
      <br><strong>Public Repos: </strong>{{ user.public_repos }}
    </p>
    <div class="card-actions justify-end">
      <a :href="user.html_url" class="btn btn-primary">View Profile</a>
    </div>
  </div>
</div>
</template>

<style scoped></style>
