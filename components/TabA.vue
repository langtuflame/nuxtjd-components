<template>
  <div>
    <h3 class="mb-2 text-lg font-semibold">Tab A</h3>
    <p>Dữ liệu: {{ data.message }}</p>
  </div>
</template>

<script>
export default {
  props: {
    data: Object
  }
}
</script>
