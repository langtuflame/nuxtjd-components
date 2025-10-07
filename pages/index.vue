<template>
  <div class="relative flex items-center">
    <LoginModal />
    <div class="container flex flex-wrap items-center px-5 py-12 mx-auto">
      <div class="pr-0 lg:w-3/5 md:w-1/2 md:pr-16 lg:pr-0">
        <nuxt-img src="/tfd-logo.png" class="w-20 mx-auto mb-12" />
        <p class="max-w-3xl py-2 mx-auto text-lg leading-loose text-left text-gray-800 md:text-md dark:text-white" v-html="$t('tfd_mission')"></p>
      </div>
      <Registration />
      <Tabs :tabs="tabList" />
    </div>
  </div>
</template>

<script>
import LoginModal from "@/components/forms/login-modal";
import Registration from "@/components/forms/registration";
import Tabs from "@/components/tab";
export default {
  components: { Registration, LoginModal, Tabs },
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
      ]
    }
  }
};
</script>
