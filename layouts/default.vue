<template>
  <div class="min-h-screen flex flex-col">
    <!-- Header -->
    <header class="z-[1000] flex flex-row text-[#001f5c] font-bold w-full items-center relative bg-gray-100 border-b-2 border-gray-400 max-sm:justify-between max-sm:relative p-2">
      
      <!-- Logo -->
      <div class="basis-1/4 items-center justify-start px-8 min-w-40 max-sm:basis-auto">
        <img src="/assets/img/logow.jpg" class="w-28 h-28 bg-transparent rounded-full object-cover" alt="Logo">
      </div>
      
      <!-- Spacer -->
      <div class="basis-1/4 max-sm:basis-auto"></div>
      
      <!-- Navigation -->
      <nav :class="[
        'z-[1000] basis-1/2 flex flex-row items-center justify-end px-8 gap-4',
        burger ? 'max-sm:basis-auto max-sm:absolute max-sm:top-full max-sm:w-full max-sm:justify-center max-sm:flex-col max-sm:gap-0 max-sm:bg-white max-sm:px-0' : 'max-sm:hidden'
      ]">
        
        <!-- Main Map -->
        <NuxtLink 
          to="/" 
          class="my-auto p-2 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:border-b-2 max-sm:border-black max-sm:text-center"
          @click="closeMenus"
        >
          Карта озер
        </NuxtLink>
        
        <!-- Laboratories Dropdown -->
        <div class="relative">
          <div 
            class="my-auto p-2 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:text-center max-sm:px-0 max-sm:pb-0 cursor-pointer" 
            @click="switch_submenu"
          >
            Лаборатории
          </div>
          
          <!-- Dropdown Menu -->
          <div 
            class="flex flex-col absolute top-full bg-white text-black w-56 text-center max-sm:relative max-sm:w-full max-sm:bg-[#001f5c] max-sm:text-white shadow-lg" 
            v-show="submenu"
          >
            <NuxtLink 
              to="/lab3" 
              class="my-auto p-2 border-b-2 border-gray-200 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:border-t-2 max-sm:text-center"
              @click="closeMenus"
            >
              Уровень воды
            </NuxtLink>
            <NuxtLink 
              to="/lab4" 
              class="my-auto p-2 border-b-2 border-gray-200 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:text-center"
              @click="closeMenus"
            >
              Прозрачность
            </NuxtLink>
            <NuxtLink 
              to="/lab5" 
              class="my-auto p-2 border-b-2 border-gray-200 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:text-center"
              @click="closeMenus"
            >
              Температура
            </NuxtLink>
            <NuxtLink 
              to="/lab6" 
              class="my-auto p-2 border-b-2 border-gray-200 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:border-black max-sm:text-center"
              @click="closeMenus"
            >
              Электропроводность
            </NuxtLink>
          </div>
        </div>
        
        
        <NuxtLink 
          to="/inform" 
          class="my-auto p-2 hover:bg-[#001f5c] hover:text-white max-sm:w-full max-sm:border-b-2 max-sm:border-black max-sm:text-center"
          @click="closeMenus"
        >
          Патогены
        </NuxtLink>
      </nav>
      
      <!-- Mobile Burger Menu (Closed State) -->
      <div 
        v-if="!burger" 
        @click="switch_burger" 
        class="max-sm:flex max-sm:flex-col max-sm:m-2 max-sm:justify-between max-sm:items-center max-sm:w-8 max-sm:h-6 cursor-pointer"
      >
        <span class="h-[3px] w-full bg-blue-950 mb-1"></span>
        <span class="h-[3px] w-full bg-blue-950 mb-1"></span>
        <span class="h-[3px] w-full bg-blue-950"></span>
      </div>
      
      <!-- Mobile Burger Menu (Open State - X) -->
      <div 
        v-else 
        class="max-sm:flex max-sm:flex-col max-sm:m-2 max-sm:justify-between max-sm:items-center max-sm:w-8 max-sm:h-6 cursor-pointer" 
        @click="switch_burger"
      >
        <span class="h-[3px] w-full bg-blue-950 rotate-45 relative top-[5px]"></span>
        <span class="h-[3px] w-full bg-blue-950 opacity-0"></span>
        <span class="h-[3px] w-full bg-blue-950 relative bottom-3 rotate-[-45deg]"></span>
      </div>
    </header>

    <!-- Main Content -->
    <main class="z-10 flex-1 p-4 bg-white">
      <div class="container mx-auto">
        <slot />
      </div>
    </main>

    <!-- Footer -->
    <footer class="flex flex-row w-full bg-gray-100 border-t-2 border-gray-400 items-center justify-center px-4 py-6 gap-6 mt-auto">
      <a href="https://www.youtube.com/" target="_blank" class="hover:opacity-80 transition-opacity">
        <img src="/assets/img/youtube.png" class="w-12 h-12" alt="YouTube">
      </a>
      <a href="https://github.com/" target="_blank" class="hover:opacity-80 transition-opacity">
        <img src="/assets/img/github.png" class="w-12 h-12" alt="GitHub">
      </a>
      <a href="https://www.facebook.com/" target="_blank" class="hover:opacity-80 transition-opacity">
        <img src="/assets/img/facebook.png" class="w-12 h-12 bg-transparent" alt="Facebook">
      </a>
    </footer>
  </div>
</template>

<script setup lang="ts">
const burger = ref<boolean>(false)
const submenu = ref<boolean>(false)

const switch_burger = () => { burger.value = !burger.value }

const switch_submenu = () => { submenu.value = !submenu.value }

const closeMenus = () => {
  burger.value = false
  submenu.value = false
}

const handleClickOutside = (event: MouseEvent) => {
  const target = event.target as HTMLElement
  if (!target.closest('nav') && !target.closest('.max-sm\\:flex')) {
    burger.value = false
    submenu.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.router-link-active {
  @apply bg-[#001f5c] text-white;
}
nav a, .relative > div {
  @apply transition-all duration-200 ease-in-out rounded;
}
@media (max-width: 640px) {
  nav:has(.max-sm\\:absolute) {
    @apply shadow-lg;
  }
}
</style>
