<template>
  <div class="w-full">
    <!-- Label -->
    <label
      v-if="label"
      :for="id"
      class="block mb-1 text-sm font-medium text-gray-700"
    >
      {{ label }}
      <span v-if="required" class="text-red-500">*</span>
    </label>

    <!-- Textarea -->
    <textarea
      ref="textarea"
      :id="id"
      :value="value"
      :placeholder="placeholder"
      :rows="rows"
      :readonly="readonly"
      :disabled="disabled"
      class="w-full px-3 py-2 transition-all duration-200 border rounded-lg outline-none resize-none focus:ring-2 focus:ring-blue-400 focus:border-blue-400"
      :class="{
        'border-gray-300 text-gray-900': !error,
        'border-red-500 focus:ring-red-400 focus:border-red-400': error,
        'bg-gray-100 cursor-not-allowed': disabled
      }"
      @input="handleInput"
    ></textarea>

    <!-- Error message -->
    <p v-if="error" class="mt-1 text-sm text-red-500">
      {{ error }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'BaseTextarea',
  props: {
    id: {
      type: String,
      default: () => `textarea-${Math.random().toString(36).substr(2, 8)}`
    },
    value: {
      type: String,
      default: ''
    },
    label: {
      type: String,
      default: ''
    },
    placeholder: {
      type: String,
      default: ''
    },
    rows: {
      type: Number,
      default: 3
    },
    required: {
      type: Boolean,
      default: false
    },
    error: {
      type: String,
      default: ''
    },
    disabled: {
      type: Boolean,
      default: false
    },
    readonly: {
      type: Boolean,
      default: false
    },
    autoResize: {
      type: Boolean,
      default: false
    }
  },
  watch: {
    value() {
      if (this.autoResize) this.adjustHeight()
    }
  },
  mounted() {
    if (this.autoResize) this.adjustHeight()
  },
  methods: {
    handleInput(e) {
      const val = e.target.value
      this.$emit('input', val)
      if (this.autoResize) this.adjustHeight()
    },
    adjustHeight() {
      const el = this.$refs.textarea
      if (!el) return
      el.style.height = 'auto'
      el.style.height = `${el.scrollHeight}px`
    }
  }
}
</script>

<style scoped>
textarea {
  line-height: 1.5;
}
</style>
