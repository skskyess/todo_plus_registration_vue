<template>
  <div id="app">
    <h1>To Do List</h1>
    <div>
      <input 
        v-model="newTask" 
        placeholder="Введите новое дело" 
        @keyup.enter="addTask"
      />
      <button @click="addTask">Добавить</button>
    </div>
    <ul>
      <li 
      
        v-for="(task, index) in tasks" 
        :key="index" 
        :class="{ completed: task.completed }"
      >
        <label>
          <input 
            type="checkbox" 
            v-model="task.completed" 
          />
          {{ task.title }}
        </label>
      </li>
    </ul>
<hr>
    <h1>Регистрация</h1>
    <form @submit.prevent="register">
      <div>
        <label for="firstName">Имя:</label>
        <input
          id="firstName"
          type="text"
          v-model="form.firstName"
          placeholder="Введите имя"
        />
      </div>
      <div>
        <label for="lastName">Фамилия:</label>
        <input
          id="lastName"
          type="text"
          v-model="form.lastName"
          placeholder="Введите фамилию"
        />
      </div>
      <div>
        <label for="birthDate">Дата рождения:</label>
        <input
          id="birthDate"
          type="date"
          v-model="form.birthDate"
        />
      </div>
      <div>
        <label for="email">Электронная почта:</label>
        <input
          id="email"
          type="email"
          v-model="form.email"
          placeholder="Введите email"
        />
      </div>
      <button :disabled="!isFormValid" type="submit">Зарегистрироваться</button>
    </form>

    <table v-if="users.length" border="1">
      <thead>
        <tr>
          <th>Имя</th>
          <th>Фамилия</th>
          <th>Дата рождения</th>
          <th>Email</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(user, index) in users" :key="index">
          <td>{{ user.firstName }}</td>
          <td>{{ user.lastName }}</td>
          <td>{{ user.birthDate }}</td>
          <td>{{ user.email }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      tasks: [
        { title: "Сделать домашнее задание", completed: false },
        { title: "Сходить в магазин", completed: true },
        { title: "Прочитать книгу", completed: false },
      ],
      newTask: "",

      form: {
        firstName: "",
        lastName: "",
        birthDate: "",
        email: "",
      },
      users: [],
    };
  },
  computed: {
    isFormValid() {
      const { firstName, lastName, birthDate, email } = this.form;

      if (!firstName || !lastName || !birthDate || !email) return false;

      const birthYear = new Date(birthDate).getFullYear();
      const currentYear = new Date().getFullYear();
      const age = currentYear - birthYear;
      if (age < 18) return false;

      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return emailRegex.test(email);
    },
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        this.tasks.push({ title: this.newTask, completed: false });
        this.newTask = "";
      }
    },

    register() {
      this.users.push({ ...this.form });
      this.form = {
        firstName: "",
        lastName: "",
        birthDate: "",
        email: "",
      };
    },
  },
};
</script>

<style>
body {
  background-color: rgb(255, 210, 218);
}

#app{
  background-color: whitesmoke;
  border-radius: 15px;
  margin: 0 auto;
}

h1 {
  font-size: 32px;
  margin-bottom: 20px;
}

input[type="text"],
input[type="date"],
input[type="email"] {
  padding: 8px;
  font-size: 14px;
  margin-bottom: 10px;
  margin-left: 10px;
}

button {
  margin-left: 10px;
  padding: 8px 12px;
  font-size: 14px;
  cursor: pointer;
}

button:disabled {
  background-color: rgb(148, 147, 147);
  cursor: not-allowed;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin: 10px 0;
}

.completed {
  text-decoration: line-through;
  color: rgb(148, 148, 148);
}

table {
  margin-top: 20px;
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 10px;
  text-align: left;
}

th {
  background-color: #f4f4f4;
}
</style>
