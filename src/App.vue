<template>
<div class="polaroid">
  <img alt="sujin logo" src="./assets/sujin.jpg">
  <div class="container">
    <HubLayout msg="Sujin's First Web App"/>
  </div>
</div>
</template>

<script>
import HubLayout from './pages/HubLayout.vue'

export default {
  name: 'App',
  components: {
    HubLayout
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
img {
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 5px;
  width: 300px;
}
img:hover {
  box-shadow: 0 0 2px 1px rgba(0, 140, 186, 0.5);
}
div.container {
  text-align: center;
  padding: 10px 20px;
}
</style>
