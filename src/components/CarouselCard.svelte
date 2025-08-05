<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Card } from '$lib/components/ui/card'

  let {
    title = '',
    description = '',
    buttonText = 'Learn More',
    buttonHref = '',
    backgroundSrc = '',
    isVideo = false,
    alt = '',
  } = $props()
</script>

<Card class="relative overflow-hidden group cursor-pointer">
  <!-- Background Media -->
  {#if isVideo}
    <video
      src={backgroundSrc}
      class="absolute inset-0 w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
      autoplay
      muted
      loop
    ></video>
  {:else}
    <img
      src={backgroundSrc}
      {alt}
      class="absolute inset-0 w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
    />
  {/if}

  <!-- Overlay -->
  <div
    class="absolute inset-0 bg-black/40 transition-opacity duration-300 group-hover:bg-black/50"
  ></div>

  <!-- Content -->
  <div class="relative z-10 flex flex-col justify-end h-64 p-6 text-white">
    <h3 class="text-xl font-semibold mb-2 line-clamp-2">{title}</h3>
    <p class="text-sm text-gray-200 mb-4 line-clamp-3">{description}</p>
    <Button variant="secondary" class="w-fit" href={buttonHref}>
      {buttonText}
    </Button>
  </div>
</Card>
