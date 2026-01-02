<script setup>
  import {ref, onMounted} from 'vue';

  const wrapper = ref(null)
  const container = ref(null)
  const planets = [
  {
    id: 1,
    name: "mercury",
    top: "1.5em",
    right: "0.8em",
    width: "2em",
    height: "2em",
    orbit: {
      top: "12.5em",
      left: "12.5em",
      width: "15em",
      height: "15em",
      animationDuration: "68.7s",
    },
  },
  {
    id: 2,
    name: "venus",
    top: "2em",
    right: "2em",
    width: "2em",
    height: "2em",
    orbit: {
      top: "10em",
      left: "10em",
      width: "20em",
      height: "20em",
      animationDuration: "48.7s",
    },
  },
  {
    id: 3,
    name: "earth",
    top: "3em",
    right: "0em",
    width: "5em",
    height: "5em",
    orbit: {
      top: "6em",
      left: "6em",
      width: "28em",
      height: "28em",
      animationDuration: "36.5s",
    },
    satellites: [
      {
        name: "moon",
        top: "0.8em",
        right: "0.2em",
        width: "1.2em",
        height: "1.2em",
        orbit: {
          top: "-1em",
          left: "-1em",
          width: "7em",
          height: "7em",
          animationDuration: "2.7s",
        },
      },
    ],
  },
  {
    id: 4,
    name: "mars",
    top: "5em",
    right: "3em",
    width: "3em",
    height: "3em",
    orbit: {
      top: "2em",
      left: "2.5em",
      width: "36em",
      height: "36em",
      animationDuration: "26.5s",
    },
  },
  {
    id: 5,
    name: 'jupiter',
    top: '6em',
    right: '3em',
    width: '5em',
    height: '5em',
    orbit: {
      top: '-2em',
      left: '-2em',
      width: '45em',
      height: '45em',
      animationDuration: '21s',
    },
  },
  {
    id: 6,
    name: 'saturn',
    top: '7em',
    right: '5em',
    width: '4.5em',
    height: '4.5em',
    orbit: {
      top: '-7em',
      left: '-7em',
      width: '55em',
      height: '55em',
      animationDuration: '17s',
    },
  },
  {
    id: 7,
    name: 'uranus',
    top: '9em',
    right: '6.5em',
    width: '4em',
    height: '4em',
    orbit: {
      top: '-12em',
      left: '-12em',
      width: '65em',
      height: '65em',
      animationDuration: '19s',
    },
  },
  {
    id: 8,
    name: 'neptune',
    top: '10em',
    right: '8em',
    width: '4em',
    height: '4em',
    orbit: {
      top: '-17em',
      left: '-17em',
      width: '75em',
      height: '75em',
      animationDuration: '15s',
    },
  },
];
const createPlanets = () => {
  planets.forEach((item) => {
    const orbit = document.createElement('div')
    const planet = document.createElement('div')

     addStyles(orbit, planet, item);

    

    if(item.satellites?.length){
      item.satellites.forEach((satelliteItem) => {
        const satelliteOrbit = document.createElement('div')
        const satellite = document.createElement('div')

        addStyles(satelliteOrbit, satellite, satelliteItem);

        satelliteOrbit.appendChild(satellite)
        planet.appendChild(satelliteOrbit)
      })
    }

    orbit.appendChild(planet)
    container.value.appendChild(orbit)
  });
};

const createStars = () => {
  for(let i = 0; i < 1200; i++) {
    const star = document.createElement('div')
    const size = `${Math.random().toFixed(2)}px`
    star.classList.add('star')
    star.style.width = size
    star.style.height = size
    star.style.top = `${Math.random() * 100}%`
    star.style.left = `${Math.random() * 100}%`
    star.style.backgroundColor = getRandomColor()

    wrapper.value.appendChild(star);
  }
}

const addStyles = (orbit, planet, item) => {
  orbit.classList.add('orbit');
    orbit.style.top = item.orbit.top
    orbit.style.left = item.orbit.left
    orbit.style.width = item.orbit.width
    orbit.style.height = item.orbit.height
    orbit.style.animation = `orbit ${item.orbit.animationDuration} linear infinite`

    planet.classList.add('planet')
    planet.style.top = item.top
    planet.style.right = item.right
    planet.style.width = item.width
    planet.style.height = item.height
    planet.style.backgroundImage = `url('/images/${item.name}.png')`
}

const getRandomColor = () => {
  const items = '0123456789ABCDEF'
  let color = '#'

  for(let i = 0; i < 6; i++) {
    color += items[Math.floor(Math.random() * 16)]
  }
  return color
}

onMounted(() => {
  createPlanets();
  createStars()
})
</script>

<template>
  <div class="wrapper" ref="wrapper">
    <div class="container" ref="container">
      <div class="sun"></div>
    </div>
  </div>  
</template>

<style lang="sass">
@keyframes orbit 
  to
    transform: rotate(360deg)

.wrapper
  display: flex
  justify-content: center
  align-items: center
  background-color:#000011
  height: 100vh
  overflow: hidden

.container
  position: relative
  width: 40em
  height: 40em

.sun
  position: absolute
  left: 15em
  top: 15em
  width: 10em
  height: 10em
  border-radius: 50%
  background: url('./images/sun.png') no-repeat 50% 50% / 130% 130%
  box-shadow: 0 0 3em rgb(255, 128, 0)
  animation: orbit 50s linear infinite

.orbit
  position: absolute
  border-style: solid
  border-color: white transparent transparent transparent 
  border-width: 0.1em 0.1em 0 0
  border-radius: 50%

.planet
  position: absolute
  border-radius: 50%
  animation: orbit 50s linear infinite
  background-size: cover
  
.star
  position: absolute
  boreder-radius: 50% 
</style>
