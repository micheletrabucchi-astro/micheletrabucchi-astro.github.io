<script setup>
  import { ref } from 'vue';
  const menuOpen = ref(false);
</script>
<!-- ####################################################################### -->
<template>
  <nav class="top-menu" aria-label="Main navigation" @keydown.esc="menuOpen = false">
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen"
            aria-controls="main-menu-links" @click="menuOpen = !menuOpen">
      {{ menuOpen ? 'Close menu' : 'Menu' }}
    </button>
    <div id="main-menu-links" class="menu-links" :class="{ open: menuOpen }">
      <div class="top-menu-item">
        <a href="#home" @click="menuOpen = false">Home</a>
      </div>
      <div class="top-menu-item">
        <a href="#research" @click="menuOpen = false">Research</a>
      </div>
      <div class="top-menu-item">
        <a href="#projects" @click="menuOpen = false">Projects</a>
      </div>
      <div class="top-menu-item">
        <a href="#publications" @click="menuOpen = false">Publications</a>
      </div>
      <div class="top-menu-item">
        <a href="#collaborations" @click="menuOpen = false">Collaborations</a>
      </div>
      <div class="top-menu-item">
        <a href="#conferences" @click="menuOpen = false">Conferences</a>
      </div>
      <div class="top-menu-item">
        <a href="#teaching" @click="menuOpen = false">Teaching</a>
      </div>
      <div class="top-menu-item">
        <a href="#outreach" @click="menuOpen = false">Outreach</a>
      </div>
      <div class="top-menu-item">
        <a href="#bio" @click="menuOpen = false">Bio</a>
      </div>
    </div>
  </nav>
</template>
<!-- ####################################################################### -->
<style scoped>
  .top-menu {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: black;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
  }
  .menu-toggle {
    display: none;
  }
  .menu-links {
    display: flex;
    justify-content: center;
    align-items: center;
  }
  .top-menu-item {
    font: 16pt 'Ubuntu';
    font-weight: 350;
    font-style: normal;
    font-family: 'Ubuntu';
    padding: 1em;
    color: #ffffff;
  }
  @media (max-width: 1279px) {
    .top-menu {
      position: sticky;
      justify-content: flex-start;
      min-height: 52px;
    }
    .menu-toggle {
      display: block;
      min-height: 52px;
      padding: 0 24px;
      font: 1.125rem Ubuntu, sans-serif;
      color: white;
      background: transparent;
      border: 0;
      cursor: pointer;
    }
    .menu-links {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      width: 100%;
      max-height: calc(100dvh - 52px);
      overflow-y: auto;
      background: black;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      align-items: stretch;
    }
    .menu-links.open {
      display: grid;
    }
    .top-menu-item {
      padding: 0;
      font-size: 1rem;
    }
    .top-menu-item a {
      display: flex;
      align-items: center;
      min-height: 48px;
      padding: 12px 24px;
    }
  }
</style>