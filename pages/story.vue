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

  <div class="max-w-md p-6 mx-auto space-y-5">
    <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseInput</h1>

    <BaseInput
      v-model="form.name"
      label="Họ và tên"
      placeholder="Nhập họ tên..."
      :required="true"
    />

    <BaseInput
      v-model="form.email"
      label="Email"
      type="email"
      placeholder="Nhập email..."
      :error="emailError"
    />

    <BaseInput
      v-model="form.password"
      label="Mật khẩu"
      type="password"
      placeholder="••••••••"
    />

    <BaseInput
      v-model="form.note"
      label="Ghi chú"
      placeholder="Không bắt buộc"
      :disabled="true"
    />

    <BaseButton class="mt-4" @click="handleSubmit">Gửi</BaseButton>
  </div>
  <div class="max-w-md p-6 mx-auto space-y-5">
    <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseSelect</h1>

    <BaseSelect
      v-model="form.country"
      label="Quốc gia"
      placeholder="Chọn quốc gia..."
      :options="countries"
      :required="true"
      :error="countryError"
    />

    <BaseSelect
      v-model="form.language"
      label="Ngôn ngữ"
      :options="languages"
      :disabled="!form.country"
      placeholder="Chọn ngôn ngữ..."
    />

    <BaseButton class="mt-4" @click="handleSubmitChoose">Gửi</BaseButton>
  </div>

   <div class="max-w-md p-6 mx-auto space-y-5">
    <h1 class="mb-4 text-2xl font-bold">Ví dụ BaseTextarea</h1>

    <BaseTextarea
      v-model="form.description"
      label="Mô tả"
      placeholder="Nhập nội dung mô tả..."
      :autoResize="true"
      :required="true"
      :error="descError"
    />

    <BaseTextarea
      v-model="form.note"
      label="Ghi chú (readonly)"
      :readonly="true"
      :value="'Đây là ghi chú chỉ đọc.'"
    />

    <BaseButton class="mt-4" @click="handleSubmitDesc">Gửi</BaseButton>
  </div>
</template>

<script>
import BaseModal from '@/components/BaseModal.vue'
import BaseButton from '@/components/BaseButton.vue'
import BaseInput from '@/components/BaseInput.vue'
import BaseSelect from '@/components/BaseSelect.vue'
import BaseTextarea from '@/components/BaseTextarea.vue'
export default {
  components: { BaseModal, BaseButton, BaseInput, BaseSelect, BaseTextarea },
  data() {
    return {
      showModal: false,
      isLoading: false,
      form: {
        name: '',
        email: '',
        password: '',
        note: '',
        country: '',
        language: '',
        description: '',
        note: ''
      },
      emailError: '',
      countries: [
        { label: 'Việt Nam', value: 'VN' },
        { label: 'Hoa Kỳ', value: 'US' },
        { label: 'Nhật Bản', value: 'JP' }
      ],
      languages: [
        { label: 'Tiếng Việt', value: 'vi' },
        { label: 'Tiếng Anh', value: 'en' },
        { label: 'Tiếng Nhật', value: 'jp' }
      ],
      countryError: '',
      descError: ''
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
    },
    handleSubmit() {
      if (!this.form.email.includes('@')) {
        this.emailError = 'Email không hợp lệ'
      } else {
        this.emailError = ''
        alert(`Dữ liệu đã gửi:\n${JSON.stringify(this.form, null, 2)}`)
      }
    },
    handleSubmitChoose() {
      if (!this.form.country) {
        this.countryError = 'Vui lòng chọn quốc gia'
      } else {
        this.countryError = ''
        alert(`Dữ liệu đã gửi:\n${JSON.stringify(this.form, null, 2)}`)
      }
    },
    handleSubmitDesc() {
      if (!this.form.description) {
        this.descError = 'Mô tả không được để trống'
      } else {
        this.descError = ''
        alert(`Dữ liệu đã gửi:\n${JSON.stringify(this.form, null, 2)}`)
      }
  }
}
</script>
