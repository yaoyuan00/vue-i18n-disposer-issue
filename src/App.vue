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
    <h2>Reproduction Steps:</h2>
    <ul>
      <li>open/refresh this page, will show two error notifications automatically</li>
      <li>after few seconds, the notifications will be dismissed</li>
      <li>open console: you will see <span style="color: red; font-weight: bold;">TypeError: Cannot read properties of
          undefined (reading
          '__disposer')</span></li>
    </ul>
  </div>
</template>
