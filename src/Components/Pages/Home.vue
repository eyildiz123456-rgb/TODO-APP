<template>
  <div class="p-8 bg-gray-100 min-h-screen">
    <h1 class="text-3xl font-bold mb-6 text-gray-800">TODO App</h1>

    <!-- Todo ekleme formu -->
    <div class="flex mb-4 gap-2">
      <input
        type="text"
        v-model="newTodo"
        placeholder="Add new todo"
        class="border p-2 rounded flex-1"
      />
      <Button @click="addTodo">Add</Button>
    </div>

    <!-- Todo listesi -->
    <div>
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @edit="editTodo"
        @delete="deleteTodo"
      />
    </div>

    <!-- Güncelleme modal -->
    <div v-if="editingTodo" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center">
      <div class="bg-white p-6 rounded shadow w-80">
        <h2 class="text-xl font-bold mb-4">Edit Todo</h2>
        <input v-model="editingTodo.text" class="border p-2 rounded w-full mb-4" />
        <div class="flex justify-end gap-2">
          <Button @click="updateTodo">Save</Button>
          <Button @click="cancelEdit">Cancel</Button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// Pages altından çık, Components altındaki dosyaları import et
import Button from '../Button.vue'
import TodoItem from '../TodoItem.vue'

export default {
  name: "Home",
  components: { Button, TodoItem },
  data() {
    return {
      newTodo: "",
      todos: [],
      editingTodo: null
    }
  },
  methods: {
    addTodo() {
      if (this.newTodo.trim() === "") return
      this.todos.push({ id: Date.now(), text: this.newTodo })
      this.newTodo = ""
    },
    editTodo(todo) {
      this.editingTodo = { ...todo } // kopya al
    },
    updateTodo() {
      const index = this.todos.findIndex(t => t.id === this.editingTodo.id)
      if (index !== -1) this.todos[index].text = this.editingTodo.text
      this.editingTodo = null
    },
    cancelEdit() {
      this.editingTodo = null
    },
    deleteTodo(id) {
      this.todos = this.todos.filter(t => t.id !== id)
    }
  }
}
</script>

<style scoped>
</style>