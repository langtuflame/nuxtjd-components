<template>
  <div class="tabs">
    <div class="flex space-x-4 border-b tab-headers">
      <button
        v-for="(tab, index) in tabs"
        :key="index"
        class="px-4 py-2"
        :class="{
          'border-b-2 border-blue-500 text-blue-600 font-semibold': activeTab === index,
          'text-gray-600 hover:text-blue-500': activeTab !== index
        }"
        @click="activeTab = index"
      >
        {{ tab.title }}
      </button>
    </div>

    <div class="mt-4 tab-content">
      <component :is="tabs[activeTab].component" :data="tabs[activeTab].data" />
    </div>
  </div>
</template>

<script>
export default {
  name: 'Tabs',
  props: {
    tabs: {
      type: Array,
      required: true,
    }
  },
  data() {
    return {
      activeTab: 0
    }
  }
}
</script>

<style scoped>
.tab-headers button {
  transition: color 0.2s, border-color 0.2s;
}
</style>
