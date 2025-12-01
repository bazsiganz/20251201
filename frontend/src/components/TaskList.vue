<template>
  <div>
    <h2>Tasks</h2>
    <table>
      <thead>
        <tr>
          <th>Title</th>
          <th>Description</th>
          <th>User</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="task in tasks" :key="task.id">
          <td>{{ task.title }}</td>
          <td>{{ task.description }}</td>
          <td>{{ task.User ? task.User.name : 'Unassigned' }}</td>
          <td>
            <button @click="deleteTask(task.id)">Delete</button>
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
      tasks: [],
    };
  },
  methods: {
    async fetchTasks() {
      const res = await fetch('http://localhost:3000/tasks');
      const data = await res.json();
      this.tasks = data;
    },
    async deleteTask(id) {
      await fetch(`http://localhost:3000/tasks/${id}`, {
        method: 'DELETE',
      });
      this.fetchTasks();
    },
  },
  created() {
    this.fetchTasks();
  },
};
</script>
