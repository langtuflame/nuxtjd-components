<template>
  <div
    class="inline-flex items-center cursor-pointer select-none"
    @click="toggle"
  >
    <div
      class="relative w-10 h-6 rounded-full transition-colors duration-300"
      :class="isChecked ? 'bg-blue-500' : 'bg-gray-300'"
    >
      <div
        class="absolute top-0.5 left-0.5 w-5 h-5 bg-white rounded-full shadow transition-transform duration-300 transform"
        :class="{ 'translate-x-4': isChecked }"
      ></div>
    </div>
    <span class="ml-2 text-sm text-gray-700">
      {{ label }}
    </span>
  </div>
</template>

<script>
export default {
  name: 'SwitchBase',
  props: {
    value: {
      type: Boolean,
      default: false
    },
    label: {
      type: String,
      default: ''
    }
  },
  computed: {
    isChecked() {
      return this.value
    }
  },
  methods: {
    toggle() {
      this.$emit('input', !this.isChecked)
      this.$emit('change', !this.isChecked)
    }
  }
}
</script>

