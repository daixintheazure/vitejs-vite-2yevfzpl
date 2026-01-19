<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <div class="container">
  <div class="menu">
    <ol>
      <li> 1 </li>
    </ol>
    
  </div>
  <div class="content">
    <HelloWorld />
  </div>
</div>
</template>

<style scoped>
.container{
  display: flex;
  gap: 20px;
}
.menu{
  width: 30px;
  padding: 20px;
  background-color: yellow;

}

.content{
  background-color: lavender;

}

</style>
