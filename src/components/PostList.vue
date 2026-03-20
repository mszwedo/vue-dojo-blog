<template>
  <div class="post-list">
    <div v-for="post in posts" :key="post.id">
      <Post :post="post"/>
    </div>
  </div>
</template>

<script>
import { onMounted, onUnmounted, onUpdated } from 'vue';
import Post from './Post.vue';

export default {
    props: ['posts'],
    components: { Post },
    setup(props) {
       onMounted(() => {
         console.log('PostList mounted', props.posts)
       })
       onUnmounted(() => {
         console.log('PostList unmounted')
       })
       onUpdated(() => {
         console.log('PostList updated')
       })
    }
}
</script>

<style>

</style>