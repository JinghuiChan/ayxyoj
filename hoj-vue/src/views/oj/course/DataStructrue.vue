<template>
  <div class="app-container">
    <header class="app-header">
      <h1>{{ pageTitle }}</h1>
      <p class="subtitle">{{ pageSubtitle }}</p>
    </header>

    <main class="app-main">
      <div class="counter-section">
        <h2>计数器示例</h2>
        <div class="counter-display">{{ count }}</div>
        <div class="counter-buttons">
          <button @click="decrement" :disabled="count <= 0">减一</button>
          <button @click="increment">加一</button>
        </div>
      </div>

      <div class="todo-section">
        <h2>待办事项</h2>
        <input
            type="text"
            v-model="newTodo"
            placeholder="输入新任务..."
            @keyup.enter="addTodo"
        >
        <button @click="addTodo">添加</button>

        <ul v-if="todos.length > 0">
          <li v-for="(todo, index) in todos" :key="index">
            <span :class="{ completed: todo.done }" @click="toggleTodo(index)">
              {{ todo.text }}
            </span>
            <button @click="removeTodo(index)">删除</button>
          </li>
        </ul>
        <p v-else>暂无待办事项</p>
      </div>
    </main>

    <footer class="app-footer">
      <p>© {{ currentYear }} Vue 示例页面</p>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      pageTitle: "Vue 示例应用",
      pageSubtitle: "一个简单的 Vue 单页应用演示",
      count: 0,
      newTodo: "",
      todos: [
        { text: "学习 Vue 基础", done: false },
        { text: "尝试数据绑定", done: true }
      ]
    };
  },
  computed: {
    currentYear() {
      return new Date().getFullYear();
    }
  },
  methods: {
    increment() {
      this.count++;
    },
    decrement() {
      if (this.count > 0) {
        this.count--;
      }
    },
    addTodo() {
      if (this.newTodo.trim()) {
        this.todos.push({
          text: this.newTodo.trim(),
          done: false
        });
        this.newTodo = "";
      }
    },
    removeTodo(index) {
      this.todos.splice(index, 1);
    },
    toggleTodo(index) {
      this.todos[index].done = !this.todos[index].done;
    }
  }
};
</script>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  color: #333;
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid #eee;
}

.subtitle {
  color: #666;
  font-size: 1.1rem;
  margin-top: -10px;
}

.app-main {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.counter-section, .todo-section {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.counter-display {
  font-size: 3rem;
  text-align: center;
  margin: 20px 0;
  color: #4a90e2;
}

button {
  padding: 8px 16px;
  margin: 0 5px;
  border: none;
  border-radius: 4px;
  background: #4a90e2;
  color: white;
  cursor: pointer;
  transition: background 0.3s;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

button:hover:not(:disabled) {
  background: #3a7bc8;
}

.todo-section input {
  padding: 8px;
  width: 60%;
  margin-right: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.todo-section ul {
  list-style: none;
  padding: 0;
  margin-top: 15px;
}

.todo-section li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.completed {
  text-decoration: line-through;
  color: #999;
}

.app-footer {
  text-align: center;
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px solid #eee;
  color: #666;
  font-size: 0.9rem;
}

@media (max-width: 600px) {
  .app-main {
    grid-template-columns: 1fr;
  }
}
</style>