<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark mb-4">
      <div class="container">
        <NuxtLink to="/" class="navbar-brand">Nuxt.js Lab 8</NuxtLink>
        <div class="navbar-nav">
          <NuxtLink to="/" class="nav-link">Trang chủ</NuxtLink>
          <NuxtLink to="/about" class="nav-link">So sánh</NuxtLink>
          <NuxtLink to="/benefits" class="nav-link">Lợi ích</NuxtLink>
        </div>
      </div>
    </nav>
    <NuxtPage />
  </div>
</template>
