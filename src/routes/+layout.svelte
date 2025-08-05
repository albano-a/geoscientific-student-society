<script lang="ts">
  import favicon from '$lib/assets/favicon4.svg'
  import Navbar from '../components/Navbar.svelte'

  let { children } = $props()
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<div>
  <Navbar />
  {@render children?.()}
</div>
