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

    <!-- Input -->
    <div class="relative">
      <input
        :id="id"
        :type="type"
        :value="value"
        :placeholder="placeholder"
        :readonly="readonly"
        :disabled="disabled"
        class="w-full px-3 py-2 transition-all duration-200 border rounded-lg outline-none focus:ring-2 focus:ring-blue-400 focus:border-blue-400"
        :class="{
          'border-gray-300 text-gray-900': !error,
          'border-red-500 focus:ring-red-400 focus:border-red-400': error,
          'bg-gray-100 cursor-not-allowed': disabled
        }"
        @input="$emit('input', $event.target.value)"
      />

      <!-- Nếu có slot icon -->
      <slot name="icon" />
    </div>

    <!-- Error message -->
    <p v-if="error" class="mt-1 text-sm text-red-500">
      {{ error }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'BaseInput',
  props: {
    id: {
      type: String,
      default: () => `input-${Math.random().toString(36).substr(2, 8)}`
    },
    value: {
      type: [String, Number],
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
    type: {
      type: String,
      default: 'text'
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
    }
  }
}
</script>

