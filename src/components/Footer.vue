<script setup>
</script>
<!-- ####################################################################### -->
<template>
  <div class="footer">
    © 2026 Michele Trabucchi, All Rights Reserved — Made with Vue.js + Vite by N⁴D — Special thanks to Marco Trabucchi — CONVERGENCE artwork and logo by&#160;<a href="https://www.artstation.com/strabucc" target="_blank">StrabuccArt</a>
  </div>
</template>
<!-- ####################################################################### -->
<style scoped>
  .footer {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: rgba(0, 0, 0, 0.33);
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 36px;
    z-index: 1000;
    font: 10pt 'Ubuntu';
    font-weight: 400;
    font-style: normal;
    font-family: 'Roboto';
    color: rgba(255, 255, 255, 0.33);
  }
  @media (max-width: 1279px) {
    .footer {
      position: static;
      display: block;
      height: auto;
      padding: 16px;
      text-align: center;
      line-height: 1.5;
      color: rgba(255, 255, 255, 0.85);
      background: rgba(0, 0, 0, 0.65);
    }
  }
</style>