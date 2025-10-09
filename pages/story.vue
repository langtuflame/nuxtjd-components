<template>
  <div class="container p-6 mx-auto">
    <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseModal Component</h1>

    <button
      class="px-4 py-2 text-white bg-blue-500 rounded hover:bg-blue-600"
      @click="showModal = true"
    >
      Mở Modal
    </button>

    <BaseModal
      v-model="showModal"
      title="Xác nhận hành động"
      @close="handleClose"
    >
      <p>Bạn có chắc chắn muốn xóa dữ liệu này không?</p>

      <template #footer>
        <button
          class="px-4 py-2 mr-2 bg-gray-200 rounded hover:bg-gray-300"
          @click="showModal = false"
        >
          Hủy
        </button>
        <button
          class="px-4 py-2 text-white bg-red-500 rounded hover:bg-red-600"
          @click="confirmDelete"
        >
          Xóa
        </button>
      </template>
    </BaseModal>
  </div>
</template>

<script>
import BaseModal from '@/components/BaseModal.vue'

export default {
  components: { BaseModal },
  data() {
    return {
      showModal: false
    }
  },
  methods: {
    handleClose() {
      console.log('Modal đã đóng')
    },
    confirmDelete() {
      console.log('Đã xác nhận xóa!')
      this.showModal = false
    }
  }
}
</script>
