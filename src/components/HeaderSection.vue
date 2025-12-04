<template>
  <header class="max-w-5xl mx-auto border-b py-2 flex justify-between border-gray-300">
    <RouterLink to="/" class="border uppercase font-semibold px-3 py-0.5 rounded bg-gray-200">
      <img src="https://genesis-alumni.s3.ap-southeast-1.amazonaws.com/general/logo.jpeg" class="w-40">
    </RouterLink>
    <nav class="flex justify-end gap-4">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
      <RouterLink to="/contact">Contact</RouterLink>
    </nav>
  </header>
</template>
