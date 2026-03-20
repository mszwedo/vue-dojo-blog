<template>
  <div class="home">
    Home
    <p ref="p">My name is {{ name }} and my age is {{ age }}</p>
    <button @click="handleClicked">Click me</button>
    <button @click="age++">Add 1 to age</button>
    <input type="text" v-model="name">
    <p></p>
    <input type="text" v-model="search">
    <p>Search term - {{ search }}</p>
    <div v-for="name in filteredNames" :key="name">{{ name }}</div>
    <button @click="handleStopWatching">Stop watch and watchEffect</button>
  </div>
</template>

<script>
import { ref, reactive, computed, watch, watchEffect } from 'vue';

export default {
  name: 'Home',
  setup() {
    console.log(this)  

    const p = ref(null)
    console.log(p, p.value)

    const name = ref('mario')
    const age = ref(30)

    const search = ref('')
    const names = ref(['mario', 'luigi', 'yoshi', 'toad', 'bowser', 'koopa', 'peach'])

    const stopWatch =watch(search, () => {
      console.log('search term changed')
    })

    const stopEffect =watchEffect(() => {
      console.log('watchEffect function ran', search.value)
    })

    const handleStopWatching = () => {
      stopWatch()
      stopEffect()
    }

    const filteredNames = computed(() => {
      return names.value.filter(name => name.includes(search.value))
    })

    const handleClicked = () => {
      // console.log(p, p.value)
      // p.value.classList.add('test')
      // p.value.textContent = 'hello, ninjas'
      name.value = 'luigi'
      age.value = 35
    }

    return {
      name,
      age,
      handleClicked,
      p,
      names,
      search,
      filteredNames,
      handleStopWatching
    }
  },
}
</script>
