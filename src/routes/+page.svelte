<script>
  import Hero from '../components/Hero.svelte'
  import { Button } from '$lib/components/ui/button'
  import Carousel from '../components/Carousel.svelte'
</script>

<main>
  <Hero />
  <hr />
  <div class="mx-auto max-w-6xl">
    <h1 class="text-3xl mb-3 text-purple-800 text-center font-bold">
      GEOSCIENTIFIC STUDENT SOCIETY
    </h1>
    <p class="text-xl text-justify">
      A Geoscientific Student Society (GSS) é o capítulo estudantil da Society
      of Exploration Geophysicists (SEG) e da European Association of
      Geoscientists & Engineers (EAGE) na Universidade Federal Fluminense (UFF),
      formado por estudantes de graduação e pós-graduação em Geofísica. A GSS
      oferece uma plataforma para estudantes se conectarem, expandirem seus
      conhecimentos e se prepararem para carreiras na indústria e no mundo
      acadêmico. A GSS também contribui para a comunidade acadêmica e
      profissional, promovendo a disseminação científica, apoiando eventos
      acadêmicos e atuando como uma ponte entre o mercado e a universidade.
      <a
        href="/about"
        class="underline text-purple-800 hover:text-purple-500 cursor-pointer"
        >Saiba mais</a
      >
    </p>
    <Carousel />
  </div>
</main>
