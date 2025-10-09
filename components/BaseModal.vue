<template>
  <transition name="fade">
    <div
      v-if="visible"
      class="flex fixed inset-0 z-50 justify-center items-center bg-black bg-opacity-50"
      @click.self="close"
    >
      <div
        class="mx-4 w-full max-w-md bg-white rounded-lg shadow-lg transition-all duration-300 transform"
      >
        <!-- Header -->
        <div class="flex justify-between items-center px-4 py-2 border-b">
          <h3 class="text-lg font-semibold">{{ title }}</h3>
          <button
            class="text-gray-400 hover:text-gray-600"
            @click="close"
            aria-label="Close"
          >
            ✕
          </button>
        </div>

        <!-- Body -->
        <div class="p-4">
          <slot />
        </div>

        <!-- Footer -->
        <div v-if="$slots.footer" class="px-4 py-2 text-right bg-gray-50 border-t">
          <slot name="footer" />
        </div>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'BaseModal',
  props: {
    value: {
      type: Boolean,
      default: false
    },
    title: {
      type: String,
      default: ''
    }
  },
  computed: {
    visible: {
      get() {
        return this.value
      },
      set(val) {
        this.$emit('input', val) // hỗ trợ v-model
      }
    }
  },
  methods: {
    close() {
      this.visible = false
      this.$emit('close')
    }
  }
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter,
.fade-leave-to {
  opacity: 0;
}
</style>
