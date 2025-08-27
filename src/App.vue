<template>
  <div id="app">
    <header>
      <h1>{{ title }}</h1>
    </header>
    
    <main>
      <div class="counter-section">
        <h2>计数器示例</h2>
        <p>当前计数: {{ count }}</p>
        <button @click="increment">增加</button>
        <button @click="decrement">减少</button>
        <button @click="reset">重置</button>
      </div>
      
      <div class="input-section">
        <h2>输入示例</h2>
        <input 
          v-model="message" 
          placeholder="输入一些文字..."
          class="input-field"
        />
        <p>你输入的内容: {{ message }}</p>
      </div>
      
      <div class="list-section">
        <h2>列表示例</h2>
        <input 
          v-model="newTodo" 
          @keyup.enter="addTodo"
          placeholder="添加新任务..."
          class="input-field"
        />
        <ul>
          <li v-for="(todo, index) in todos" :key="index">
            {{ todo }}
            <button @click="removeTodo(index)" class="remove-btn">删除</button>
          </li>
        </ul>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      title: 'Vue 3 学习项目',
      count: 0,
      message: '',
      newTodo: '',
      todos: ['学习Vue基础', '理解组件', '掌握响应式数据']
    }
  },
  methods: {
    increment() {
      this.count++
    },
    decrement() {
      this.count--
    },
    reset() {
      this.count = 0
    },
    addTodo() {
      if (this.newTodo.trim()) {
        this.todos.push(this.newTodo)
        this.newTodo = ''
      }
    },
    removeTodo(index) {
      this.todos.splice(index, 1)
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin: 0;
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
}

header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 30px;
}

h1 {
  margin: 0;
  font-size: 2.5em;
}

main {
  display: grid;
  gap: 30px;
}

.counter-section, .input-section, .list-section {
  background: white;
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  border: 1px solid #e1e5e9;
}

h2 {
  color: #34495e;
  margin-top: 0;
  margin-bottom: 20px;
}

button {
  background: #3498db;
  color: white;
  border: none;
  padding: 10px 20px;
  margin: 5px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

button:hover {
  background: #2980b9;
}

.input-field {
  width: 100%;
  max-width: 300px;
  padding: 10px;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
  margin-bottom: 10px;
}

.input-field:focus {
  outline: none;
  border-color: #3498db;
}

ul {
  list-style: none;
  padding: 0;
  text-align: left;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  margin: 5px 0;
  background: #f8f9fa;
  border-radius: 5px;
  border-left: 4px solid #3498db;
}

.remove-btn {
  background: #e74c3c;
  padding: 5px 10px;
  font-size: 12px;
}

.remove-btn:hover {
  background: #c0392b;
}

body {
  margin: 0;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
}
</style>
