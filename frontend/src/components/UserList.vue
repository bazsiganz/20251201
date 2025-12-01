<template>
  <div>
    <h2>Users</h2>
    <table>
      <thead>
        <tr>
          <th>Name</th>
          <th>Email</th>
          <th>Tasks</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.name }}</td>
          <td>{{ user.email }}</td>
          <td>
            <ul>
              <li v-for="task in user.Tasks" :key="task.id">{{ task.title }}</li>
            </ul>
          </td>
          <td>
            <button @click="deleteUser(user.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      users: [],
    };
  },
  methods: {
    async fetchUsers() {
      const res = await fetch('http://localhost:3000/users');
      const data = await res.json();
      this.users = data;
    },
    async deleteUser(id) {
      await fetch(`http://localhost:3000/users/${id}`, {
        method: 'DELETE',
      });
      this.fetchUsers();
    },
  },
  created() {
    this.fetchUsers();
  },
};
</script>
