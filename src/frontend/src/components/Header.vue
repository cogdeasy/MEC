<template>
  <div class="wrapper">
    <nav
      class="
        font-sans
        flex flex-row
        justify-start
        text-center
        sm:flex-row sm:text-left sm:justify-start
        bg-rrblue-800
        w-h
        h-16
        leading-16
      "
    >
      <div class="mr-4 ml-6">
        <a href="/"
          ><img
            class="h-10 mt-3 w-auto"
            src="../assets/img/rolls-royce-logo.png"
            alt="Rolls-Royce"
        /></a>
      </div>
      <div class="h-16">
        <router-link class="" :to="{ name: 'Home' }"
          ><div
            class="
              text-xl
              leading-16
              no-underline
              text-white
              hover:text-white
              mr-6
              font-sans
            "
          >
            <span class="text-rrpink-400" v-if="env == 'development'">dev</span
            >Rolls-Royce Meeting Efficiency Calculator
          </div></router-link
        >
      </div>
      <div class="h-16">
        <router-link :to="{ name: 'About' }"
          ><div
            class="
              h-full
              w-auto
              px-6
              inline-block
              no-underline
              text-white
              hover:text-white hover:bg-rrblue-600
            "
          >
            About
          </div></router-link
        >
      </div>
    </nav>
  </div>
</template>

<script setup lang="ts">
const env = import.meta.env.VITE_ENV;
</script>

<style scoped>
.userDropDownFade-enter-active,
.userDropDownFade-leave-active {
  transition: all 0.1s ease-in-out;
}

.userDropDownFade-enter-from,
.userDropDownFade-leave-to {
  opacity: 0;
  transform: translateY(-12px);
}
</style>
