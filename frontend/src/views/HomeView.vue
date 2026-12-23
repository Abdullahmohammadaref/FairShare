<script setup>
import { supabase } from '../../utils/supabase'
import { useRouter } from 'vue-router'

const router = useRouter()

const createRoom = async () => {
  try {
    const { data, error } = await supabase.from('Rooms').insert({}).select()

    if (error) {
      throw error
    }

    await router.push({ name: 'room', params: { roomId: data[0].id } })
  } catch (error) {
    alert(error.message)
  }
}
</script>

<template>
  <main
    class="home-bg min-h-screen w-full text-ink font-sans antialiased flex items-center justify-center px-4 sm:px-6 py-10"
  >
    <article
      class="w-full max-w-md bg-[#f5f4f0] border border-[#cdd6cf] rounded-2xl px-8 py-12 sm:px-12 sm:py-14 flex flex-col items-center text-center gap-5 shadow-[0_12px_32px_-20px_rgba(23,27,24,0.28)]"
    >
      <h1
        class="font-serif text-5xl sm:text-6xl font-medium tracking-[-0.025em] text-[#171b18] leading-none"
      >
        FairShare
      </h1>
      <p class="text-sm sm:text-[15px] leading-relaxed text-[#58625b] max-w-[22rem]">
        Best solution for splitting bills fairly between friends and family.
      </p>
      <button
        type="button"
        @click="createRoom"
        class="create-btn mt-3 w-full sm:w-auto min-w-[11.5rem] px-7 py-3 rounded-xl text-white text-sm sm:text-[15px] font-medium tracking-[0.01em] cursor-pointer focus:outline-none focus-visible:ring-2 focus-visible:ring-[#7b9669] focus-visible:ring-offset-2 focus-visible:ring-offset-[#f5f4f0]"
      >
        Create room
      </button>
    </article>
  </main>
</template>

<style scoped>
.home-bg {
  background-color: #e2e8e4;
  background-image: radial-gradient(circle at 50% 35%, #eef2ef 0%, #e2e8e4 72%);
}

.create-btn {
  background-color: #5c784a;
  box-shadow:
    0 1px 2px rgba(23, 27, 24, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.14);
  transition:
    background-color 180ms ease,
    transform 140ms ease,
    box-shadow 180ms ease,
    opacity 180ms ease;
}

.create-btn:hover {
  background-color: #4f683f;
  box-shadow:
    0 6px 16px -6px rgba(23, 27, 24, 0.25),
    inset 0 1px 0 rgba(255, 255, 255, 0.18);
  transform: translateY(-1px);
}

.create-btn:active {
  transform: translateY(0) scale(0.99);
}
</style>
