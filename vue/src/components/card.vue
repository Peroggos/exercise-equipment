<template>
  
  <div class="relative bg-slate-600  rounded-2xl m-5 p-10  transition hover:-translate-y-2 hover:shadow-xl">
    <div class="relative w-20 h-20">
    <svg class="w-full h-full" viewBox="0 0 36 36">
      <!-- Фон -->
      <circle
        cx="18"
        cy="18"
        r="15.9155"
        class="fill-none stroke-gray-200"
        stroke-width="2"
      />
      
      <!-- Прогресс -->
      <circle
        cx="18"
        cy="18"
        r="15.9155"
        class="fill-none stroke-blue-600 transition-all duration-500"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="circumference - (progress / 100) * circumference"
        stroke-width="2"
        stroke-linecap="round"
      />
    </svg>
    
    <!-- Текст в центре -->
    <div class="absolute inset-0 flex items-center justify-center">
      <span class="text-sm font-bold">{{ progress }}%</span>
    </div>
  </div>
  <P class="flex flex-1">Матиматика</P>
  </div>
</template>

<script>
export default {
  props: {
    progress: {
      type: Number,
      default: 0
    }
  },
  computed: {
    circumference() {
      return 2 * Math.PI * 15.9155
    }
  }
}
</script>

<style>

</style>