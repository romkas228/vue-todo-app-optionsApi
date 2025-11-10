<script lang="ts">

import StatusFilter from './components/StatusFilter.vue';
import type { FIlterType } from './types/FilterType';
import type { Todo } from './types/Todo';
import TodoItem from './components/TodoItem.vue';
import * as todoApi from './api/todo';
import Message from './components/Message.vue';

export default {
  name: 'TodoApp',
  components: {
    StatusFilter,
    TodoItem,
    Message,
  },

  data() {
    return {
      todos: [] as Todo[],
      title: '' as string,
      errorMessage: '' as string,
      status: 'all' as FIlterType,
    };
  },

  computed: {
    activeTodos(): Todo[] {
      return this.todos.filter(todo => !todo.completed);
    },

    visibleTodos(): Todo[] {
      if (this.status === 'active') {
        return this.activeTodos;
      }
      if (this.status === 'completed') {
        return this.todos.filter(todo => todo.completed);
      }
      return this.todos;
    },
  },

  async mounted() {
    try {
      this.todos = await todoApi.getTodos();
    } catch (error) {
      this.errorMessage = 'Unable to load todos';
    }
  },

  methods: {
    async addTodo() {
      if (!this.title) {
        this.errorMessage = 'Title should not be empty';
        return;
      }

      try {
        const newTodo = await todoApi.createTodo(this.title);
        this.todos.push(newTodo);
        this.title = '';
      } catch (error) {
        this.errorMessage = 'Unable to add todo';
      }
    },

    async deleteTodo(id: number) {
      try {
        await todoApi.deletedTodo(id);
        this.todos = this.todos.filter(todo => todo.id !== id);
      } catch (error) {
        this.errorMessage = 'Unable to delete todo';
      }
    },

    async updateTodo({ id, title, completed }: Todo) {
      try {
        const updatedTodo = await todoApi.upadateTodo({ id, title, completed });
        const currentTodo = this.todos.find(todo => todo.id === id);
        if (currentTodo) {
          Object.assign(currentTodo, updatedTodo);
        }
      } catch (error) {
        this.errorMessage = 'Unable to update todo';
      }
    },

    clearCompleted() {
      this.todos = this.activeTodos;
    },
  },
};
</script>

<template>
  <div class="todoapp">
    <h1 class="todoapp__title">todos {{ todos.length }}</h1>

    <div class="todoapp__content">
      <header class="todoapp__header">
        <button
          type="button"
          class="todoapp__toggle-all"
          :class="{ active: activeTodos.length === 0 }"
        ></button>

        <form @submit.prevent="addTodo">
          <input
            type="text"
            class="todoapp__new-todo"
            placeholder="What needs to be done?"
            v-model="title"
            @input="errorMessage = ''"
          />
        </form>
      </header>

      <TransitionGroup
        class="todoapp__main"
        name="todolist"
        tag="section"
        v-if="todos.length > 0"
      >
        <TodoItem
          v-for="todo in visibleTodos"
          :key="todo.id"
          :todo="todo"
          @delete="deleteTodo(todo.id)"
          @update="updateTodo($event)"
        />
      </TransitionGroup>

      <footer class="todoapp__footer">
        <span class="todo-count">{{ activeTodos.length }} todos left</span>

        <StatusFilter v-model="status" />

        <button
          type="button"
          class="todoapp__clear-completed"
          :disabled="todos.length === activeTodos.length"
          @click="clearCompleted"
        >
          Clear completed
        </button>
      </footer>

      <Message
        v-if="errorMessage"
        class="is-warning"
        :hidden="!errorMessage"
        @close="errorMessage = ''"
      >
        <template #header>
          <p>Server Error</p>
        </template>

        <template #default>
          {{ errorMessage }}
        </template>
      </Message>
    </div>
  </div>
</template>

<style scoped>
.todolist-enter-active,
.todolist-leave-active {
  max-height: 60px;
  transition: all 0.5s ease;
}
.todolist-enter-from,
.todolist-leave-to {
  opacity: 0;
  max-height: 0;
  transform: scaleY(0);
}
</style>
