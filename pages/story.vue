<template>
  <div class="container p-6 mx-auto">
    <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseModal Component</h1>

    <button class="px-4 py-2 text-white bg-blue-500 rounded hover:bg-blue-600" @click="showModal = true">
      Mở Modal
    </button>

    <BaseModal v-model="showModal" title="Xác nhận hành động" @close="handleClose">
      <p>Bạn có chắc chắn muốn xóa dữ liệu này không?</p>

      <template #footer>
        <button class="px-4 py-2 mr-2 bg-gray-200 rounded hover:bg-gray-300" @click="showModal = false">
          Hủy
        </button>
        <button class="px-4 py-2 text-white bg-red-500 rounded hover:bg-red-600" @click="confirmDelete">
          Xóa
        </button>
      </template>
    </BaseModal>

    <div class="p-6 space-y-4">
      <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseButton</h1>

      <BaseButton @click="onSave">Lưu</BaseButton>

      <BaseButton variant="secondary">Huỷ</BaseButton>

      <BaseButton variant="danger" @click="onDelete">Xoá</BaseButton>

      <BaseButton variant="text" @click="onMore">Xem thêm</BaseButton>

      <BaseButton :loading="isLoading" @click="simulateLoading">
        Đang xử lý...
      </BaseButton>
    </div>
  </div>
</template>

<script>
import BaseModal from '@/components/BaseModal.vue'
import BaseButton from '@/components/BaseButton.vue'
export default {
  components: { BaseModal, BaseButton },
  data() {
    return {
      showModal: false,
      isLoading: false
    }
  },
  methods: {
    handleClose() {
      console.log('Modal đã đóng')
    },
    confirmDelete() {
      console.log('Đã xác nhận xóa!')
      this.showModal = false
    },
    onSave() {
      alert('Đã lưu!')
    },
    onDelete() {
      alert('Đã xoá!')
    },
    onMore() {
      console.log('Xem thêm...')
    },
    simulateLoading() {
      this.isLoading = true
      setTimeout(() => (this.isLoading = false), 1500)
    }
  }
}
</script>
