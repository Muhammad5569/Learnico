<template>
    <div class="relative w-full overflow-hidden bg-[#FCD8CA] py-10">
        <!-- Slider -->
        <div class="flex transition-transform duration-700 ease-in-out"
            :style="{ transform: `translateX(-${currentIndex * (cardWidth + gap)}px)` }">
            <div v-for="(testimonial, index) in testimonials" :key="index" class="flex-shrink-0"
                :style="{ marginRight: index !== testimonials.length - 1 ? gap + 'px' : '0px' }">
                <div class="bg-white w-[400px] h-[328px] rounded-[16px] shadow-md p-6 flex flex-col justify-between">
                    <!-- Stars -->
                    <div class="flex">
                        <span v-for="i in 5" :key="i">
                            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor"
                                class="size-6">
                                <path fill-rule="evenodd"
                                    d="M10.788 3.21c.448-1.077 1.976-1.077 2.424 0l2.082 5.006 5.404.434c1.164.093 1.636 1.545.749 2.305l-4.117 3.527 1.257 5.273c.271 1.136-.964 2.033-1.96 1.425L12 18.354 7.373 21.18c-.996.608-2.231-.29-1.96-1.425l1.257-5.273-4.117-3.527c-.887-.76-.415-2.212.749-2.305l5.404-.434 2.082-5.005Z"
                                    clip-rule="evenodd" />
                                </svg>
                        </span>
                    </div>

                    <!-- Quote -->
                    <p class="text-gray-700 text-[15px] leading-[22px] mt-4">
                        "{{ testimonial.quote }}"
                    </p>

                    <!-- User -->
                    <div class="flex items-center mt-6">
                        <img :src="testimonial.avatar" alt="user" class="w-10 h-10 object-cover" />
                        <div class="ml-3">
                            <p class="text-gray-900 font-semibold">
                                {{ testimonial.name }}
                            </p>
                            <p class="text-gray-500 text-sm">{{ testimonial.role }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const cardWidth = 400;
const gap = 32;

const testimonials = [
    {
        name: "Mollie Hall",
        role: "Design System Manager, @Company",
        quote:
            "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique. Duis cursus, mi quis viverra ornare.",
        avatar: "https://i.pravatar.cc/100?img=1",
    },
    {
        name: "Lori Bryson",
        role: "UX Designer, @Company",
        quote:
            "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique. Duis cursus, mi quis viverra ornare.",
        avatar: "https://i.pravatar.cc/100?img=2",
    },
    {
        name: "John Smith",
        role: "Frontend Developer, @Company",
        quote:
            "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique. Duis cursus, mi quis viverra ornare.",
        avatar: "https://i.pravatar.cc/100?img=3",
    },
    {
        name: "John Goodman",
        role: "Backend Developer, @Company",
        quote:
            "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique. Duis cursus, mi quis viverra ornare.",
        avatar: "https://i.pravatar.cc/100?img=4",
    },
];

const currentIndex = ref(0);
const visibleCards = 2; // how many are visible at once
let intervalId = null;

onMounted(() => {
    intervalId = setInterval(() => {
        currentIndex.value =
            (currentIndex.value + 1) %
            (testimonials.length - visibleCards + 1); // prevents going into "void"
    }, 4000);
});

onUnmounted(() => {
    clearInterval(intervalId);
});
</script>
