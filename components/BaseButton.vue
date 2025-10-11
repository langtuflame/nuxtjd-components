<template>
  <button
    :type="type"
    :disabled="disabled || loading"
    class="inline-flex items-center justify-center font-medium transition-colors duration-200 rounded-lg focus:outline-none"
    :class="[
      sizeClasses,
      variantClasses,
      disabled || loading ? 'opacity-60 cursor-not-allowed' : 'cursor-pointer'
    ]"
    @click="$emit('click', $event)"
  >
    <span v-if="loading" class="w-4 h-4 mr-2 border-2 border-white rounded-full animate-spin border-t-transparent"></span>
    <slot />
  </button>
</template>

<script>
export default {
  name: 'BaseButton',
  props: {
    type: {
      type: String,
      default: 'button'
    },
    variant: {
      type: String,
      default: 'primary', // primary | secondary | danger | text
    },
    size: {
      type: String,
      default: 'md', // sm | md | lg
    },
    loading: {
      type: Boolean,
      default: false
    },
    disabled: {
      type: Boolean,
      default: false
    }
  },
  computed: {
    variantClasses() {
      switch (this.variant) {
        case 'primary':
          return 'bg-blue-600 text-white hover:bg-blue-700'
        case 'secondary':
          return 'bg-gray-200 text-gray-800 hover:bg-gray-300'
        case 'danger':
          return 'bg-red-500 text-white hover:bg-red-600'
        case 'text':
          return 'bg-transparent text-blue-600 hover:underline'
        default:
          return 'bg-gray-200 text-gray-800'
      }
    },
    sizeClasses() {
      switch (this.size) {
        case 'sm':
          return 'px-3 py-1.5 text-sm'
        case 'lg':
          return 'px-5 py-3 text-lg'
        default:
          return 'px-4 py-2 text-base'
      }
    }
  }
}
</script>

<style scoped>
/* hiệu ứng spin cho icon loading */
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.animate-spin {
  animation: spin 1s linear infinite;
}
</style>
