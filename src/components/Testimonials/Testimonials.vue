<script setup lang="ts">
import Carousel from './Carousel.vue';
</script>
<template>
<div class="relative">
<div class="max-w-[1280px] mx-auto rounded-[16px] md:rounded-[20px] lg:rounded-[24px] overflow-hidden bg-[#FCD8CA] pt-[48px] md:pt-[72px] lg:pt-[96px] left-1/2 -translate-x-1/2 absolute px-[16px] md:px-[32px] lg:px-0">
<div class="max-w-full md:max-w-[770px] mx-auto px-[16px] md:px-0">
<div class="mx-auto bg-white w-[100px] h-[30px] text-[14px] flex justify-center items-center">
<p>Testimonials</p>
</div>
<h1 class="text-[28px] md:text-[38px] lg:text-[48px] text-[#1F2937] font-[Poppins] mt-[11px] text-center">What our students say</h1>
<p class="text-[16px] md:text-[17px] lg:text-[18px] text-[#4B5563] mt-[20px] md:mt-[24px] lg:mt-[30px] text-center">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique.</p>
</div>
<div>
<Carousel/>
</div>
</div>
</div>
</template>