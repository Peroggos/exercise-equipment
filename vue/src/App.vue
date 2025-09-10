<script setup>
import Header from './components/Header.vue';
import ListCard from './components/listcard.vue';
</script>

<template>
<div>
<Header />
   <div class="  w-4/5 m-auto   rounded-xl shadow-2xl my-10">
      <h2 class="text-3xl font-bold">Все програмы</h2>
        <ListCard />
  </div>
</div>
</template>

<style scoped></style>
