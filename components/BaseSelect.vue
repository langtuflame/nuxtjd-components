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

    <!-- Select -->
    <div class="relative">
      <select
        :id="id"
        :value="value"
        :disabled="disabled"
        class="w-full px-3 py-2 transition-all duration-200 bg-white border rounded-lg outline-none focus:ring-2 focus:ring-blue-400 focus:border-blue-400"
        :class="{
          'border-gray-300 text-gray-900': !error,
          'border-red-500 focus:ring-red-400 focus:border-red-400': error,
          'bg-gray-100 cursor-not-allowed text-gray-500': disabled
        }"
        @change="$emit('input', $event.target.value)"
      >
        <option value="" disabled hidden v-if="placeholder">{{ placeholder }}</option>

        <option
          v-for="(option, index) in options"
          :key="index"
          :value="option.value"
        >
          {{ option.label }}
        </option>
      </select>
    </div>

    <!-- Error message -->
    <p v-if="error" class="mt-1 text-sm text-red-500">
      {{ error }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'BaseSelect',
  props: {
    id: {
      type: String,
      default: () => `select-${Math.random().toString(36).substr(2, 8)}`
    },
    value: {
      type: [String, Number],
      default: ''
    },
    label: {
      type: String,
      default: ''
    },
    options: {
      type: Array,
      default: () => [] // [{ label: 'Option 1', value: '1' }]
    },
    placeholder: {
      type: String,
      default: 'Chọn một giá trị'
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
    }
  }
}
</script>

<style scoped>
select:disabled {
  pointer-events: none;
}
</style>
