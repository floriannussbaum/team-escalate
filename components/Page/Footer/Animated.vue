<template>
  <div
    ref="mainEl"
    :class="[
      isMainSticky ? 'fixed left-0 w-full overflow-hidden' : 'relative',
      !isFooterInViewport && 'bottom-0',
    ]"
  >
    <slot name="mainContent" />
  </div>

  <!-- Spacer for replaces main tag visually -->
  <div
    aria-hidden="true"
    :style="{ height: isMainSticky ? `${mainHeight}px` : '0px' }"
  />

  <div
    ref="footerTrigger"
    aria-hidden="true"
    class="relative bg-gray-300 blur-2xl"
    :style="{ height: `${footerHeight}px` }"
  />

  <div
    ref="footerEl"
    class="fixed bottom-0 left-0 z-500 w-full text-white"
    :style="{
      transform: `translateY(${(1 - progress) * 100}%)`,
    }"
  >
    <div
      aria-hidden="true"
      class="h-24 w-full bg-[--bg-primary]"
      :style="{
        marginBottom: '-2px', // Fix small gap on mobile
        clipPath: `polygon(0% ${progress * 90}%, 100% 0%, 100% 100%, 0% 100%)`,
      }"
    />
    <div
      class="bg-[--bg-primary]"
      :style="{
        paddingTop: '2px', // Fix small gap on mobile
      }"
    >
      <slot name="footerContent" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, nextTick, onMounted, onUnmounted, provide } from 'vue'
import { useResize } from '~/composables/useResize'

const router = useRouter()
const { height: viewportHeight } = useWindowSize()
const win = useWindowSafe()

let removeAfterEach: (() => void) | null = null
let scrollOutTimer: ReturnType<typeof setTimeout> | undefined
const isScrollOutPending = ref<boolean>(false)

const mainEl = ref<HTMLElement | null>(null)
const footerEl = ref<HTMLElement | null>(null)
const footerTrigger = ref<HTMLElement | null>(null)
const isMainSticky = ref<boolean>(false)
const isFooterInViewport = ref<boolean>(false)
const mainHeight = ref<number>(0)
const footerHeight = ref<number>(0)
const progress = ref<number>(0)
const isFooterVisible = computed<boolean>(() => progress.value > 0)

useResizeObserver([mainEl, footerEl], () => measure())
useResize(() => measure())

function getViewportHeight(): number {
  // Fix mobile flicker bug when footer is back to exit viewport
  return win.visualViewport?.height || viewportHeight.value
}

function updateFooter(): void {
  if (!footerTrigger.value || !footerHeight.value) return
  const viewport = getViewportHeight()
  const { top } = footerTrigger.value.getBoundingClientRect()
  progress.value = Math.min(
    Math.max((viewport - top) / footerHeight.value, 0),
    1,
  )
  isMainSticky.value = progress.value > 0
  isFooterInViewport.value = top + win.scrollY < viewport
  if (!isMainSticky.value) isScrollOutPending.value = false
}

async function measure(): Promise<void> {
  if (!mainEl.value || !footerEl.value) return
  const height = mainEl.value.offsetHeight
  mainHeight.value =
    isScrollOutPending.value && isMainSticky.value
      ? Math.max(height, mainHeight.value)
      : height // Fix bug nav slide on mobile Firefox
  footerHeight.value = footerEl.value.offsetHeight
  await nextTick() // Spacer and trigger have the new heights
  updateFooter()
  if (isScrollOutPending.value) scheduleScrollOut()
}

function scrollFooterOut(): void {
  if (!isFooterVisible.value) return
  isScrollOutPending.value = true
  scheduleScrollOut()
}

function scheduleScrollOut(): void {
  clearTimeout(scrollOutTimer)
  scrollOutTimer = setTimeout(async () => {
    isScrollOutPending.value = false
    await measure() // Apply the final main height at once
    if (!footerTrigger.value || !isFooterVisible.value) return
    const { top } = footerTrigger.value.getBoundingClientRect()
    win.scrollTo({
      top: Math.ceil(win.scrollY + top - getViewportHeight()),
      behavior: 'smooth',
    })
  }, 150)
}

onMounted(() => {
  removeAfterEach = router.afterEach((to, from) => {
    if (to.path !== from.path) win.scrollTo({ top: 0 }) // Start new page on top
  })
  win.addEventListener('scroll', updateFooter, { passive: true })
  measure()
})

onUnmounted(() => {
  win.removeEventListener('scroll', updateFooter)
  if (removeAfterEach) removeAfterEach()
  clearTimeout(scrollOutTimer)
})

provide('scrollFooterOut', scrollFooterOut)
provide('isFooterVisible', isFooterVisible)
</script>
