<template>
    <footer class="bg-[#00353B] text-white">
        <!-- Newsletter Section -->
        <div class="flex gap-14">
            <div class="px-8 py-12 border-b border-gray-600">
                <div class="max-w-7xl mx-auto">
                    <div class="flex flex-col lg:flex-col lg:items-center lg:justify-between gap-8">
                        <div class="lg:max-w-md">
                            <p class="text-gray-300 leading-relaxed">
                                Join our newsletter to stay up to date on features and releases.
                            </p>
                        </div>
                        <div class="flex flex-col sm:flex-col gap-4 lg:flex-shrink-0">
                            <input type="email" placeholder=""
                                class="px-4 py-3 rounded bg-white text-gray-900 placeholder-gray-500 flex-1 sm:min-w-[280px] focus:outline-none focus:ring-2 focus:ring-blue-400" />
                            <button
                                class="px-6 py-3 bg-green-600 hover:bg-green-700 text-white rounded font-medium transition-colors">
                                Subscribe
                            </button>
                        </div>
                    </div>
                    <p class="text-xs text-gray-400 mt-4">
                        By subscribing you agree to with our Privacy Policy and provide consent to receive updates from
                        our company.
                    </p>
                </div>
            </div>

            <!-- Links Section -->
            <div class="px-8 py-12">
                <div class="max-w-7xl mx-auto">
                    <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
                        <!-- Pages Column -->
                        <div>
                            <h3 class="font-semibold text-white mb-4">Pages</h3>
                            <ul class="space-y-3">
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Home</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">About</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Contact</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Blog</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Courses</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Teachers</a>
                                </li>
                            </ul>
                        </div>

                        <!-- CMS Pages Column -->
                        <div>
                            <h3 class="font-semibold text-white mb-4">CMS Pages</h3>
                            <ul class="space-y-3">
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Blog Post</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Blog
                                        Categories</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Courses
                                        Single</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Courses
                                        Categories</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Product
                                        Page</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Product
                                        Categories</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Teachers
                                        Single</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Episode
                                        Single</a></li>
                            </ul>
                        </div>

                        <!-- Account Pages Column -->
                        <div>
                            <h3 class="font-semibold text-white mb-4">Account Pages</h3>
                            <ul class="space-y-3">
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Login</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Sign Up</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Forgot
                                        Password</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Reset
                                        Password</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Email
                                        Confirmation</a></li>
                            </ul>
                        </div>

                        <!-- Utility Pages Column -->
                        <div>
                            <h3 class="font-semibold text-white mb-4">Utility Pages</h3>
                            <ul class="space-y-3">
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Style Guide</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Changelog</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Licenses</a>
                                </li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">404</a></li>
                                <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Password</a>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Bottom Section -->
        <div class="px-8 py-6 border-t border-gray-600">
            <div class="max-w-7xl mx-auto flex flex-col sm:flex-col justify-between items-center gap-4">
                <div class="text-sm text-gray-300">
                    © Learnica by Minimal Square. Powered by
                    <a href="#" class="text-white hover:underline">Webflow</a>.
                </div>
                <div class="flex space-x-3">
                    <!-- Facebook Icon -->
                    <a href="#"
                        class="w-10 h-10 bg-green-600 hover:bg-green-700 rounded flex items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                            <path
                                d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z" />
                        </svg>
                    </a>
                    <!-- Twitter Icon -->
                    <a href="#"
                        class="w-10 h-10 bg-green-600 hover:bg-green-700 rounded flex items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                            <path
                                d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z" />
                        </svg>
                    </a>
                    <!-- Instagram Icon -->
                    <a href="#"
                        class="w-10 h-10 bg-green-600 hover:bg-green-700 rounded flex items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                            <path
                                d="M12.017 0C5.396 0 .029 5.367.029 11.987c0 6.62 5.367 11.987 11.988 11.987 6.62 0 11.987-5.367 11.987-11.987C24.014 5.367 18.637.001 12.017.001zM8.449 16.988c-1.297 0-2.448-.596-3.197-1.536-.748-.94-1.197-2.2-1.197-3.452s.449-2.512 1.197-3.452c.749-.94 1.9-1.536 3.197-1.536s2.448.596 3.197 1.536c.748.94 1.197 2.2 1.197 3.452s-.449 2.512-1.197 3.452c-.749.94-1.9 1.536-3.197 1.536zm7.718 0c-1.297 0-2.448-.596-3.197-1.536-.748-.94-1.197-2.2-1.197-3.452s.449-2.512 1.197-3.452c.749-.94 1.9-1.536 3.197-1.536s2.448.596 3.197 1.536c.748.94 1.197 2.2 1.197 3.452s-.449 2.512-1.197 3.452c-.749.94-1.9 1.536-3.197 1.536z" />
                        </svg>
                    </a>
                </div>
            </div>
        </div>
    </footer>
</template>

<script>
export default {
    name: 'Footer'
}
</script>