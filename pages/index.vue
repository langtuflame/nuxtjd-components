<template>
  <div class="flex relative items-center">
    <LoginModal />
    <div class="container flex flex-wrap items-center px-5 py-12 mx-auto">
      <div class="pr-0 lg:w-3/5 md:w-1/2 md:pr-16 lg:pr-0">
        <nuxt-img src="/tfd-logo.png" class="mx-auto mb-12 w-20" />
        <p class="py-2 mx-auto max-w-3xl text-lg leading-loose text-left text-gray-800 md:text-md dark:text-white" v-html="$t('tfd_mission')"></p>
      </div>
      <Registration />
      <Tabs :tabs="tabList" />
      <SwitchBase
        v-model="isActive"
        label="Bật thông báo"
        @change="handleSwitch"
      />
    </div>
  </div>
</template>

<script>
import LoginModal from "@/components/forms/login-modal";
import Registration from "@/components/forms/registration";
import Tabs from "@/components/tab";
import SwitchBase from '@/components/SwitchBase.vue'
export default {
  components: { Registration, LoginModal, Tabs, SwitchBase },
  middleware: "guest",
  data() {
    return {
      tabList: [
        {
          title: 'Thông tin',
          component: TabA,
          data: { message: 'Xin chào từ Tab A!' }
        },
        {
          title: 'Danh sách',
          component: TabB,
          data: { items: ['Táo', 'Chuối', 'Cam'] }
        }
      ],
      isActive: false
    }
  },
  methods: {
    handleSwitch(val) {
      console.log('Trạng thái mới:', val)
    }
  }
};
</script>
