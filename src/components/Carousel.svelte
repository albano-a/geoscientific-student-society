<script lang="ts">
  import Autoplay from 'embla-carousel-autoplay'
  import * as Card from '$lib/components/ui/card/index.js'
  import CarouselCard from './CarouselCard.svelte'
  import * as Carousel from '$lib/components/ui/carousel/index.js'
  import { Progress } from '$lib/components/ui/progress/index.js'

  const img_videos = [
    {
      title: 'Society of Exploration Geophysicists',
      description:
        'A Society of Exploration Geophysicists (SEG) é uma organização global sem fins lucrativos com a missão de conectar o mundo da geofísica aplicada.',
      buttonText: 'Saiba Mais',
      buttonHref: 'https://seg.org/',
      backgroundSrc:
        'https://seg.org/wp-content/uploads/2022/09/banner-publications.mp4',
      isVideos: true,
      alt: 'First video thumbnail',
    },
    {
      title: 'European Association of Geoscientists & Engineers',
      description:
        'A Associação Europeia de Geocientistas e Engenheiros (EAGE) é uma associação profissional multidisciplinar para geocientistas e engenheiros.',
      buttonText: 'Saiba Mais',
      buttonHref: 'https://eage.org/',
      backgroundSrc:
        'https://www.youtube.com/watch?v=pKELYrNTWkc&ab_channel=SpotlightOnNationalPublicTelevision',
      isVideo: true,
      alt: 'Second video thumbnail',
    },
    {
      title: 'GeofisicaHub',
      description:
        'Você já se sentiu perdido ao tentar entender Geofísica? Ou precisa de ajuda para se orientar? Seja qual for a sua situação, você está no caminho certo! Bem-vindo ao GeofisicaHub, onde você encontrará tudo o que precisa para seus estudos e trabalhos na área. Clique abaixo para saber mais! E se você não conhece a Geofísica e chegou aqui por acaso, venha descobrir mais sobre essa ciência fascinante!',
      buttonText: 'Explore',
      buttonHref: 'https://geofisicahub.me/',
      backgroundSrc: 'https://i.imgur.com/53tIyKZ.png',
      isVideo: false,
      alt: 'Third video thumbnail',
    },
  ]

  const delay = 15000
  const maxSeconds = delay / 1000
  let countdown = $state(delay / 1000)

  $effect(() => {
    const interval = setInterval(() => {
      countdown = countdown - 1 <= 0 ? maxSeconds : countdown - 1
    }, 1000)

    return () => clearInterval(interval)
  })

  let progressValue = $derived((maxSeconds - countdown) * 1000)
</script>

<div>
  <Carousel.Root
    opts={{
      loop: true,
    }}
    plugins={[
      Autoplay({
        delay: delay,
      }),
    ]}
    class="w-full max-w-4xl mx-auto"
  >
    <Carousel.Content>
      {#each img_videos as item, i}
        <Carousel.Item>
          <div class="p-1">
            <CarouselCard
              title={item.title}
              description={item.description}
              buttonText={item.buttonText}
              backgroundSrc={item.backgroundSrc}
              isVideo={item.isVideo}
              alt={item.alt}
              buttonHref={item.buttonHref}
            />
          </div>
        </Carousel.Item>
      {/each}
    </Carousel.Content>
    <Progress
      value={progressValue}
      max={delay}
      class="h-1 bg-gray-200 transition-all duration-1000 ease-linear [&>div]:bg-purple-800 "
    />
    <Carousel.Previous />
    <Carousel.Next />
  </Carousel.Root>
</div>
