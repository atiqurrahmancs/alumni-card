<script setup>
defineProps({
   founder: Object,
})
</script>

<template>
   <div
        class="relative rounded-3xl overflow-hidden shadow-lg shadow-blue-50 transition bg-white hover:shadow-blue-200"
      >
        <div class="grid grid-cols-1 sm:grid-cols-3">

          <!-- Left Card -->
          <div class="bg-linear-to-br to-blue-600 from-blue-400 p-6 flex flex-col justify-center items-center text-white">
            <img
              :src="founder.img"
              alt="Founder Image"
              class="w-28 h-28 rounded-full border-4 border-white shadow-md mb-4 object-cover"
            />
            <p class="text-xs uppercase tracking-wider font-semibold opacity-90">
              {{ founder.title }}
            </p>
            <h2 class="text-lg font-bold mt-1">{{ founder.name }}</h2>
            <p class="text-white/80 text-sm text-center leading-tight mt-1 whitespace-pre-line">
              {{ founder.designation }}
            </p>
          </div>

          <!-- Right Card -->
          <div class="col-span-2 p-8 bg-gray-50 relative flex items-center">
            <div class="absolute top-3 left-4 text-6xl lg:text-9xl text-gray-300 font-serif select-none">“</div>
            <p class="text-gray-700 text-md lg:text-xl leading-relaxed pl-8 text-justify whitespace-pre-line">
              {{ founder.quote }}
            </p>
          </div>

        </div>
      </div>
</template>