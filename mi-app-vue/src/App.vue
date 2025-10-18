<template>
  <div class="app-container">
    <header>
      <section class="search-container">
        <h1 style="font-family: Arial, Helvetica, sans-serif; color: white;">facebook</h1>
        <input type="text" placeholder="Buscar..." />
      </section>
    </header>
    <div class="main">
      <section class="sidebar-container">
        <img id="profile_photo" src="https://img-new.cgtrader.com/items/5836622/12775a8fe1/large/shadow-the-hedgehog-3-fan-art-3d-model-12775a8fe1.webp" alt="Profile Photo">
        <h3>Nombre de Usuario</h3>
        <nav id="app-nav">
          <ul>
            <li><a href="#" @click="cambiarSeccion('inicio')">Inicio</a></li>
            <li><a href="#" @click="cambiarSeccion('perfil')">Perfil</a></li>
            <li><a href="#" @click="cambiarSeccion('fotos')">Fotos</a></li>
          </ul>
        </nav>
        <div class="friends-list">
          <h4>Amigos</h4>
          <img src="https://sm.ign.com/ign_es/news/e/exclusive-/exclusive-sonic-the-hedgehog-speeds-into-new-magic-the-gathe_4v4p.jpg" alt="friend1">
          <img src="https://cdn.thingiverse.com/renders/44/e5/18/4f/5a/1c95f56195f74ea592aaf42a83c3a97f_display_large.jpg" alt="friend2">
          <img src="https://cdn.polyspeak.ai/speakmaster/b73f0ebccf114c5984d0883077b3ac43.webp" alt="friend3">
        </div>
      </section>
        <section id="posts-container" v-if="seccionActual === 'inicio'">
          <input 
            type="text" 
            placeholder="¿Qué estás pensando?" 
            v-model="nuevaPublicacion" 
            @keyup.enter="publicar"
          />
          <button @click="publicar">Publicar</button> 
          <div class="post" v-for="post in publicaciones" :key="post.id">
            <h2>{{ post.usuario }}</h2>
            <p>{{ post.contenido }}</p>
          </div>
        </section>
        <section id="profile-container" v-if="seccionActual === 'perfil'">
          <section id="info_data">
            <h1>Nombre</h1>
            <h2>Email</h2>
            <h2>Teléfono</h2>
            <h2>Intereses</h2>
            <h2>Situación sentimental</h2>
          </section>
          <section id="info_profile_photo">
            <img src="https://img-new.cgtrader.com/items/5836622/12775a8fe1/large/shadow-the-hedgehog-3-fan-art-3d-model-12775a8fe1.webp" alt="info_profile_photo">
          </section>
        </section>
        <section id="photos-container" v-if="seccionActual === 'fotos'">
          <h2>Fotos</h2>
          <div class="photo-grid">
            <img v-for="n in 9" :key="n" :src="'https://img-new.cgtrader.com/items/5836622/12775a8fe1/large/shadow-the-hedgehog-3-fan-art-3d-model-12775a8fe1.webp' + n" :alt="'Foto ' + n" />
          </div>
        </section>
    </div>
  </div>
</template>
<script setup>
import { ref } from 'vue';
const seccionActual = ref('inicio');
const cambiarSeccion = (seccion) => {
  seccionActual.value = seccion;
};
const nuevaPublicacion = ref('');
const publicaciones = ref([
  { id: 1, usuario: 'Usuario 1', contenido: '¡Hola a todos! Mi primera publicación en Vue.' },
  { id: 2, usuario: 'Usuario 2', contenido: 'Aprendiendo a usar v-for en mis posts.' }
]);
const publicar = () => {
  if (nuevaPublicacion.value.trim() !== '') {  
    const nuevoPost = {
      id: publicaciones.value.length + 1,
      usuario: 'Nombre de Usuario', 
      contenido: nuevaPublicacion.value
    };
    publicaciones.value.unshift(nuevoPost); 
    nuevaPublicacion.value = '';
  }
};
</script>
<style>
.search-container{
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 20px;
  background-color: blue;
  padding: 10px;
}
.search-container input {
    width: 20%;
    box-sizing: border-box;
    border: none;
    outline: none;
    font-size: 1rem;
    padding: 10px 15px;
    border-radius: 3%;
}
.search-container h1 {
    margin: 0;
    font-size: 2rem;
    background-color: blue;
    color: white;
    padding: 10px;
    border-radius: 5px;
}
.main {
    display: grid;
    grid-template-columns: 1fr 2fr;
    width: 100%;
    height: 100%;
}
#app-nav a{
    background-color: skyblue;
    border-radius: 3%;
    padding: 10px;
    text-decoration: none;
    color: inherit;
    gap:10px;
    color: blue;
}
#profile_photo {
    width: 250px; 
    height: 250px; 
    border-radius: 50%; 
    object-fit: cover;  
    margin-bottom: 10px;
    padding: 20px; 
}
.friends-list img{
    width: 80px;
    height: 80px;
    border-radius: 50%;
    margin: 5px;
}
.post {
    border: 1px solid #ccc;
    padding: 10px;
    margin-bottom: 10px;
    border-radius: 5px;
}
.photo-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}
.photo-grid img {
    width: 100%;
    height: auto;
    border-radius: 5px; 
}
#info_profile_photo img {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    object-fit: cover;
}
#info_data {
    display: flex;
    flex-direction: column;
    gap: 10px;
}
.sidebar-container {
    align-items: center;
    gap: 20px;
    padding-left: 20px;
    max-width: 100%;
    text-align: left;
    margin-top: 0;
    background-color: skyblue; 
    color: #333; 
}
#app-nav {
    margin-top: 20px; 
}
#app-nav li {
    margin-bottom: 10px; 
}
#app-nav a:hover {
    background-color: deepskyblue; 
    color: white; 
}
#app-nav h3 {
    font-size: 2rem; 
    margin-bottom: 20px;
}
#app-nav h4 {
    font-size: 1.5rem; 
    margin-top: 30px; 
    margin-bottom: 10px; 
}
#app-nav ul {
    list-style: none; 
    padding: 0;       
    margin: 0;        
    display: flex;    
    flex-direction: column; 
    gap: 10px;        
    font-size: 1.2rem; 
}
#posts-container input {
    width: 80%;
    box-sizing: border-box;
    border: 1px solid blue;
    outline: none;
    font-size: 1rem;
    padding: 10px 15px;
    border-radius: 5px;
    margin-bottom: 10px;
    gap: 10px;
}
#posts-container button {
    padding: 10px 20px;
    font-size: 1rem;
    border: none;
    border-radius: 5px;
    background-color: blue;
    color: white;
    cursor: pointer;
    margin-left: 10px;
}
#posts-container button:hover {
    background-color: darkblue;
} 
.post h2 {
    margin: 0 0 10px 0;
}
.post p {
    margin: 0;
}
#profile-container {
    display: flex;
    gap: 20px;
    align-items: center;
    padding: 20px;
}
#info_data h1, #info_data h2 {
    margin: 5px 0;
    color: darkblue;
}
#info_profile_photo {
    text-align: center;
}
#info_profile_photo img {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    object-fit: cover;
}
#photos-container {
    padding: 20px;
}
#photos-container h2 {
    margin-bottom: 20px;
    color: darkblue;
}
</style>