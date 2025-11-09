<template>
  <div class="user-card" :class="{ adult: userData.age > 18 }">
    <img :src="userData.photo" alt="Photo" class="photo" />
    <h3>{{ userData.firstName }} {{ userData.lastName }}</h3>
    <p><strong>Посада:</strong> {{ userData.position }}</p>

    <p v-if="userData.age > 18">
      <strong>Вік:</strong> {{ userData.age }}
    </p>

    <p><strong>Стать:</strong> {{ userData.gender === 'male' ? 'Чоловіча' : 'Жіноча' }}</p>

    <div v-if="userData.hobbies.length">
      <strong>Хобі:</strong>
      <ul>
        <li v-for="(hobby, i) in userData.hobbies" :key="i">{{ hobby }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
interface User {
  firstName: string
  lastName: string
  gender: 'male' | 'female'
  age: number
  position: string
  photo: string
  hobbies: string[]
}

defineProps<{
  userData: User
}>()
</script>

<style scoped>
.user-card {
  border: 2px solid #e0e0e0;
  border-radius: 16px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 6px 12px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
  background: #fff;
}

.user-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0,0,0,0.15);
}

.photo {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 12px;
  border: 3px solid #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.adult {
  border-color: #1976d2;
  background: linear-gradient(135deg, #e3f2fd, #bbdefb);
}

.user-card:not(.adult) {
  border-color: #ff9800;
  background: linear-gradient(135deg, #fff3e0, #ffe0b2);
}

h3 {
  margin: 8px 0;
  color: #333;
  font-size: 1.3em;
}

p {
  margin: 6px 0;
  color: #555;
  font-size: 0.95em;
}

ul {
  padding: 0;
  margin: 8px 0 0;
  list-style: none;
}

li {
  margin: 4px 0;
  font-size: 0.9em;
  color: #666;
}
</style>
