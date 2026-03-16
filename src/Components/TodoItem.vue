<template>
  <div class="flex items-center justify-between bg-white p-3 rounded shadow mb-2">
    <span>{{ todo.text }}</span>
    <div class="flex gap-2">
      <button class="text-green-500" @click="$emit('edit', todo)">Edit</button>
      <button class="text-red-500" @click="$emit('delete', todo.id)">Delete</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "TodoItem",
  props: {
    todo: Object
  }
}
</script>