<script setup>
import { onMounted } from 'vue';
import { notification } from 'ant-design-vue/es'
const [notice, defaultContextHolder] = notification.useNotification();

onMounted(() => {
  notice.error({
    message: 'Error',
    description: 'This is vue-i18n test',
  })
  notice.error({
    message: 'Error2',
    description: 'This is vue-i18n test',
  })
});
</script>

<template>
  <div>
    <defaultContextHolder />
  </div>
</template>
