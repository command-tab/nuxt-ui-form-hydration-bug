<template>
  <u-form :state="state">
    <u-form-field label="Serial Number" name="serialnumber">
      <u-input v-model="state.serialnumber" />
    </u-form-field>
  </u-form>
</template>

<script setup>
const state = reactive({
  serialnumber: ''
})
</script>
