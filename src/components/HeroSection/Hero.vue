<script setup lang="ts">
import About_us from './About_us.vue';

</script>

<template>
    <div class="bg-[#00353B]">
        <div class=" mx-auto px-4 ">
            <div class="max-w-[1280px] mx-auto pb-[100px]">
                <div class="bg-[#00353B] flex md:justify-between justify-center items-center">
                    <div class="max-w-[600px]">
                        <h1 class="text-white text-[34px] text-center font-[400] font-[Poppins]
                                md:pt-[115px]  md:text-[56px] md:leading-[67.2px] md:text-start ">
                            Become an No-Code expert and find a job
                        </h1>
                        <p class="text-center mt-[30px] text-white text-[17px] font-[400] leading-[27px]
                                md:text-start ">Lorem ipsum dolor sit
                            amet,
                            consectetur adipiscing elit. Vestibulum vel molestie magna curabitur
                            tincidunt nunc sit amet.</p>
                        <div class="flex mt-[40px] text-white justify-center md:justify-normal items-center">
                            <button class="bg-[#22A45A] px-[19px] py-[13px] rounded-[8px] text-[16px]">Explore
                                Cources</button>
                            <button class="flex items-center gap-2 ml-4">
                                <p class="text-white text-base font-medium">Watch Video</p>
                                <div class="flex items-center justify-center rounded-full bg-white w-6 h-6">
                                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor"
                                        class="w-4 h-4 text-black">
                                        <path fill-rule="evenodd"
                                            d="M4.5 5.653c0-1.427 1.529-2.33 2.779-1.643l11.54 6.347c1.295.712 1.295 2.573 0 3.286L7.28 19.99c-1.25.687-2.779-.217-2.779-1.643V5.653Z"
                                            clip-rule="evenodd" />
                                    </svg>
                                </div>
                            </button>
                        </div>
                        <div class="flex justify-center md:justify-normal items-center gap-[18px] mt-[48px]">
                            <!-- Profile images -->
                            <div class="flex -space-x-2">
                                <img class="w-[48px] h-[48px] border-2 border-white"
                                    src="https://randomuser.me/api/portraits/women/44.jpg" alt="User 1">
                                <img class="w-[48px] h-[48px] border-2 border-white"
                                    src="https://randomuser.me/api/portraits/men/32.jpg" alt="User 2">
                                <img class="w-[48px] h-[48px] border-2 border-white"
                                    src="https://randomuser.me/api/portraits/women/65.jpg" alt="User 3">
                                <img class="w-[48px] h-[48px] border-2 border-white"
                                    src="https://randomuser.me/api/portraits/men/71.jpg" alt="User 4">
                            </div>
                            <div class=" items-center gap-2">
                                <!-- Stars -->
                                <div class="flex text-yellow-400 gap-1">
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor"
                                        class="w-[24px] h-[24px]" viewBox="0 0 24 24">
                                        <path
                                            d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.87 1.4-8.168L.132 9.211l8.2-1.193z" />
                                    </svg>
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor"
                                        class="w-[24px] h-[24px]" viewBox="0 0 24 24">
                                        <path
                                            d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.87 1.4-8.168L.132 9.211l8.2-1.193z" />
                                    </svg>
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor"
                                        class="w-[24px] h-[24px]" viewBox="0 0 24 24">
                                        <path
                                            d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.87 1.4-8.168L.132 9.211l8.2-1.193z" />
                                    </svg>
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor"
                                        class="w-[24px] h-[24px]" viewBox="0 0 24 24">
                                        <path
                                            d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.87 1.4-8.168L.132 9.211l8.2-1.193z" />
                                    </svg>
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor"
                                        class="w-[24px] h-[24px]" viewBox="0 0 24 24">
                                        <path
                                            d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.87 1.4-8.168L.132 9.211l8.2-1.193z" />
                                    </svg>
                                </div>
                                <!-- Text -->
                                <p class="text-white text-[16px]">From 3k+ reviews</p>
                            </div>
                        </div>
                    </div>
                    <div class="hidden lg:block">
                        <img src="../../assets/0c1d8ce959c8a63ddd3dfcdd28b1038823f1eba7.jpg" alt="pic"
                            class="rounded-[24px] w-[600px] h-[640px] object-cover">
                    </div>
                </div>
                <p class="mx-auto mt-[80px] pb-[190px] text-center text-white text-[18px]">Trusted by the world's best
                    companies</p>
                <About_us />
            </div>
        </div>
    </div>
</template>
