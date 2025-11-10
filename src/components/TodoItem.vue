<template>
  <div
    class="todo"
    :class="{ completed: todo.completed }"
  >
    <label class="todo__status-label">
      <input
        type="checkbox"
        class="todo__status"
        :checked="todo.completed"
        @change="$emit('update', { ...todo, completed: !todo.completed })"
      />
    </label>
    <form
      v-if="editing"
      @submit.prevent="rename"
    >
      <input
        ref="titleField"
        type="text"
        class="todo__title-field"
        placeholder="Empty todo will be deleted"
        @keyup.escape="editing = false"
        @blur="rename"
        v-model.trim="newTitle"
      />
    </form>

    <template v-else>
      <span
        class="todo__title"
        @dblclick="startEditing"
      >
        {{ todo.title }}
      </span>
      <button
        type="button"
        class="todo__remove"
        @click="$emit('delete')"
      >
        ×
      </button>
    </template>

    <div
      class="modal overlay"
    >
      <div class="modal-background has-background-white-ter" />
      <div class="loader" />
    </div>
  </div>
</template>

<script lang="ts">
import { nextTick } from 'vue';
import { Todo } from '../types/Todo';

export default {
  props: {
    todo: {
      type: Object as PropType<Todo>,
      required: true,
    },
  },
  emits: ['delete', 'update'],
  data() {
    return {
      newTitle: this.todo.title,
      editing: false,
    };
  },
  methods: {
    rename() {
      if (!this.editing) return;

      this.editing = false;

      if (this.newTitle === this.todo.title) {
        return;
      }

      if (!this.newTitle) {
        this.$emit('delete');
        return;
      }
      this.$emit('update', { ...this.todo, title: this.newTitle });
    },

    async startEditing() {
      this.newTitle = this.todo.title;
      this.editing = true;

      await nextTick();
      const input = this.$refs.titleField as HTMLInputElement | undefined;
      if (input) {
        input.focus();
      }
    },
  },
};
</script>

<style lang="scss" scoped></style>
