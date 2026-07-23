<template>
  <footer>
    <div class="container d-flex justify-content-between align-items-center flex-wrap gap-2">
      <span class="footer-text">© 2026 Chhorn Vuthy. All rights reserved.</span> 
      <a href="#hero" class="footer-back">Back to top ↑</a>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterSection'
}
</script>

<style scoped>
footer {
  background-color: #111128;
  border-top: 1px solid #1f1f3d;
  padding: 24px 0;
}

.footer-text {
  font-size: 13px;
  color: #444466;
}

.footer-back {
  font-size: 13px;
  color: #666680;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-back:hover {
  color: #7c6ff7;
}
</style>
