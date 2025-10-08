<template>
    <div class="bg-[#00353B]">
        <div class="mx-auto px-4">
            <div class="max-w-[1280px] mx-auto">
                <header class="text-white py-3">
                    <div class="flex items-center justify-between md:justify-center">
                        <!-- Mobile Menu Button -->
                        <button @click="mobileMenuOpen = !mobileMenuOpen"
                            class="md:hidden p-2 text-white hover:text-[#7EE8FA] transition-colors"
                            aria-label="Toggle menu">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
                                stroke="currentColor" class="w-6 h-6">
                                <path v-if="mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round"
                                    d="M6 18L18 6M6 6l12 12" />
                                <path v-else stroke-linecap="round" stroke-linejoin="round"
                                    d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
                            </svg>
                        </button>

                        <!-- Desktop Navigation -->
                        <nav class="hidden md:flex items-center justify-center w-full max-w-[1440px] mx-auto">
                            <ul class="flex justify-center items-center gap-6 text-base font-normal flex-1">
                                <li>
                                    <a href="#" class="hover:text-[#7EE8FA] transition-colors">
                                        Home
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="hover:text-[#7EE8FA] transition-colors">
                                        About
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="hover:text-[#7EE8FA] transition-colors">
                                        Blog
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="hover:text-[#7EE8FA] transition-colors">
                                        Contact
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="hover:text-[#7EE8FA] transition-colors">
                                        Courses
                                    </a>
                                </li>
                            </ul>
                        </nav>

                        <!-- Right Side Actions -->
                        <div class="flex items-center gap-4 md:gap-6">
                            <!-- Search -->
                            <button class="flex items-center hover:text-[#7EE8FA] transition-colors group">
                                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"
                                    stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                                    <path stroke-linecap="round" stroke-linejoin="round"
                                        d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
                                </svg>
                                <span class="hidden sm:block font-normal text-base px-2">
                                    Search
                                </span>
                            </button>

                            <!-- Cart -->
                            <button class="flex items-center hover:text-[#7EE8FA] transition-colors group">
                                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"
                                    stroke-width="1.5" stroke="currentColor" class="w-6 h-6">
                                    <path stroke-linecap="round" stroke-linejoin="round"
                                        d="M2.25 3h1.386c.51 0 .955.343 1.087.835l.383 1.437M7.5 14.25a3 3 0 0 0-3 3h15.75m-12.75-3h11.218c1.121-2.3 2.1-4.684 2.924-7.138a60.114 60.114 0 0 0-16.536-1.84M7.5 14.25 5.106 5.272M6 20.25a.75.75 0 1 1-1.5 0 .75.75 0 0 1 1.5 0Zm12.75 0a.75.75 0 1 1-1.5 0 .75.75 0 0 1 1.5 0Z" />
                                </svg>
                                <span class="hidden sm:block font-normal text-base px-2">
                                    Cart
                                </span>
                            </button>

                            <!-- Sign Up Button -->
                            <button
                                class="bg-white rounded-lg text-black text-base font-normal px-6 py-3 hover:bg-gray-100 transition-colors whitespace-nowrap">
                                Sign Up
                            </button>
                        </div>
                    </div>

                    <!-- Mobile Menu -->
                    <transition name="slide">
                        <nav v-if="mobileMenuOpen" class="md:hidden mt-4 pb-4 border-t border-gray-700 pt-4">
                            <ul class="flex flex-col gap-4">
                                <li>
                                    <a href="#" class="block py-2 hover:text-[#7EE8FA] transition-colors"
                                        @click="mobileMenuOpen = false">
                                        Home
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="block py-2 hover:text-[#7EE8FA] transition-colors"
                                        @click="mobileMenuOpen = false">
                                        About
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="block py-2 hover:text-[#7EE8FA] transition-colors"
                                        @click="mobileMenuOpen = false">
                                        Blog
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="block py-2 hover:text-[#7EE8FA] transition-colors"
                                        @click="mobileMenuOpen = false">
                                        Contact
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="block py-2 hover:text-[#7EE8FA] transition-colors"
                                        @click="mobileMenuOpen = false">
                                        Courses
                                    </a>
                                </li>
                            </ul>
                        </nav>
                    </transition>
                </header>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const mobileMenuOpen = ref(false);
</script>

<style scoped>
.slide-enter-active,
.slide-leave-active {
    transition: all 0.3s ease;
}

.slide-enter-from {
    opacity: 0;
    transform: translateY(-10px);
}

.slide-leave-to {
    opacity: 0;
    transform: translateY(-10px);
}
</style>