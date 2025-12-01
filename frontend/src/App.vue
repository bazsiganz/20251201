<template>
  <div id="app">
    <h1>User and Task Management</h1>
    <div class="forms-container">
      <div class="form">
        <h2>Add User</h2>
        <form @submit.prevent="addUser">
          <input v-model="newUser.name" placeholder="Name" required />
          <input v-model="newUser.email" placeholder="Email" required />
          <button type="submit">Add User</button>
        </form>
      </div>
      <div class="form">
        <h2>Add Task</h2>
        <form @submit.prevent="addTask">
          <input v-model="newTask.title" placeholder="Title" required />
          <input v-model="newTask.description" placeholder="Description" required />
          <select v-model="newTask.userId" required>
            <option disabled value="">Please select a user</option>
            <option v-for="user in users" :key="user.id" :value="user.id">
              {{ user.name }}
            </option>
          </select>
          <button type="submit">Add Task</button>
        </form>
      </div>
    </div>
    <UserList ref="userList" />
    <TaskList ref="taskList" />
  </div>
</template>

<script>
import UserList from './components/UserList.vue';
import TaskList from './components/TaskList.vue';

export default {
  components: {
    UserList,
    TaskList,
  },
  data() {
    return {
      newUser: {
        name: '',
        email: '',
      },
      newTask: {
        title: '',
        description: '',
        userId: '',
      },
      users: [],
    };
  },
  methods: {
    async addUser() {
      await fetch('http://localhost:3000/users', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(this.newUser),
      });
      this.newUser.name = '';
      this.newUser.email = '';
      this.$refs.userList.fetchUsers();
      this.fetchUsersForDropdown();
    },
    async addTask() {
      await fetch('http://localhost:3000/tasks', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(this.newTask),
      });
      this.newTask.title = '';
      this.newTask.description = '';
      this.newTask.userId = '';
      this.$refs.taskList.fetchTasks();
    },
     async fetchUsersForDropdown() {
      const res = await fetch('http://localhost:3000/users');
      const data = await res.json();
      this.users = data;
    },
  },
  created() {
    this.fetchUsersForDropdown();
  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.forms-container {
  display: flex;
  justify-content: space-around;
  margin-bottom: 20px;
}

.form {
  border: 1px solid #ccc;
  padding: 20px;
  border-radius: 5px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #ddd;
  padding: 8px;
}

th {
  background-color: #f2f2f2;
}
</style>