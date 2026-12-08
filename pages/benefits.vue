<!-- pages/benefits.vue -->
<template>
  <div class="container mt-4">
    <h1 class="mb-3">Lợi ích khi sử dụng Nuxt.js</h1>
    <ul class="list-group mb-3">
      <li class="list-group-item">Hỗ trợ SSR và CSR cho hiệu suất tối ưu.</li>
      <li class="list-group-item">Quản lý routing tự động thông qua hệ thống Pages.</li>
      <li class="list-group-item">Tích hợp dễ dàng với Vuex cho quản lý trạng thái.</li>
      <li class="list-group-item">Hỗ trợ SEO tốt hơn nhờ SSR.</li>
      <li class="list-group-item">Quản lý cấu hình đơn giản với các modules có sẵn.</li>
    </ul>
    <div class="d-flex gap-2">
      <router-link to="/" class="btn btn-secondary">Trở về trang chính</router-link>
      <router-link to="/about" class="btn btn-primary">Xem so sánh với Vue.js</router-link>
    </div>
  </div>
</template>
