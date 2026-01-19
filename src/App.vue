<script setup>
import HelloWorld from './components/HelloWorld.vue'
function change(type){
  const content = document.getElementById("info");

  if(type === "1"){
    content.innerHTML = '<h2> ok</h2>';
  }
    if(type === "2"){
    content.innerHTML = '<h2> No</h2>';
    }
    if(type === "3"){
    content.innerHTML = '<h2> Yes</h2>';
  }
}
</script>

<template>
  <div class="container">
  <div class="menu">
    <ol>
      <li><button onclick="change('1')">One</button></li>
      <li><button onclick="change('2')">Two</button></li>
      <li><button onclick="change('3')">Three</button></li>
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
  background-color: blue;

}

.content{
  background-color: lavender;

}

</style>
