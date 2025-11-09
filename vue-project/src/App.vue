<template>
  <div class="container">
    <h1>Список користувачів</h1>

    <div class="toolbar">
      <button @click="filter = 'all'" :class="{ active: filter === 'all' }">Всі</button>
      <button @click="filter = 'male'" :class="{ active: filter === 'male' }">Чоловіки</button>
      <button @click="filter = 'female'" :class="{ active: filter === 'female' }">Жінки</button>
    </div>

    <div class="grid">
      <UserCard
        v-for="user in filteredUsers"
        :key="user.firstName + user.lastName"
        :user-data="user"
      />
    </div>

    <p v-if="filteredUsers.length === 0" class="empty">Список юзерів пустий</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import UserCard from './components/UserCard.vue'

interface User {
  firstName: string
  lastName: string
  gender: 'male' | 'female'
  age: number
  position: string
  photo: string
  hobbies: string[]
}

const filter = ref<'all' | 'male' | 'female'>('all')

const users = ref<User[]>([
  { firstName: 'Олена', lastName: 'Коваль', gender: 'female', age: 28, position: 'Frontend Developer', photo: 'https://randomuser.me/api/portraits/women/1.jpg', hobbies: ['Йога', 'Читання', 'Подорожі'] },
  { firstName: 'Максим', lastName: 'Шевченко', gender: 'male', age: 17, position: 'Студент', photo: 'https://randomuser.me/api/portraits/men/2.jpg', hobbies: ['Геймінг', 'Футбол'] },
  { firstName: 'Софія', lastName: 'Лисенко', gender: 'female', age: 24, position: 'UI/UX Designer', photo: 'https://randomuser.me/api/portraits/women/3.jpg', hobbies: ['Малювання', 'Фотографія'] },
  { firstName: 'Ігор', lastName: 'Петренко', gender: 'male', age: 35, position: 'Backend Engineer', photo: 'https://randomuser.me/api/portraits/men/4.jpg', hobbies: ['Програмування', 'Велоспорт'] },
  { firstName: 'Анна', lastName: 'Мельник', gender: 'female', age: 30, position: 'Project Manager', photo: 'https://randomuser.me/api/portraits/women/5.jpg', hobbies: ['Організація', 'Кулінарія'] },
  { firstName: 'Дмитро', lastName: 'Бойко', gender: 'male', age: 16, position: 'Школяр', photo: 'https://randomuser.me/api/portraits/men/6.jpg', hobbies: ['Робототехніка'] },
  { firstName: 'Юлія', lastName: 'Ткач', gender: 'female', age: 26, position: 'QA Engineer', photo: 'https://randomuser.me/api/portraits/women/7.jpg', hobbies: ['Тестування', 'Танці'] },
  { firstName: 'Віталій', lastName: 'Кравець', gender: 'male', age: 40, position: 'DevOps', photo: 'https://randomuser.me/api/portraits/men/8.jpg', hobbies: ['Linux', 'Автоматизація'] },
  { firstName: 'Марія', lastName: 'Савченко', gender: 'female', age: 22, position: 'HR Manager', photo: 'https://randomuser.me/api/portraits/women/9.jpg', hobbies: ['Психологія', 'Подкасти'] },
  { firstName: 'Олексій', lastName: 'Мороз', gender: 'male', age: 29, position: 'Fullstack Developer', photo: 'https://randomuser.me/api/portraits/men/10.jpg', hobbies: ['Vue.js', 'Node.js', 'Музика'] }
])

const filteredUsers = computed(() => {
  if (filter.value === 'all') return users.value
  return users.value.filter(u => u.gender === filter.value)
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px 20px;
  font-family: 'Segoe UI', sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
  color: #1a1a1a;
  font-size: 2.2em;
}

.toolbar {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: 30px;
}

.toolbar button {
  padding: 10px 20px;
  border: 2px solid #1976d2;
  background: white;
  color: #1976d2;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.toolbar button.active,
.toolbar button:hover {
  background: #1976d2;
  color: white;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.empty {
  text-align: center;
  font-size: 1.3em;
  color: #999;
  margin-top: 50px;
  font-style: italic;
}
</style>
