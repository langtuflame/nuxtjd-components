<template>
  <div>
    <h3 class="mb-2 text-lg font-semibold">Tab B</h3>
    <ul>
      <li v-for="(item, i) in data.items" :key="i">{{ item }}</li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    data: Object
  }
}
</script>
