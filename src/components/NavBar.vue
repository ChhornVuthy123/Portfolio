<template>
  <nav class="navbar navbar-expand-lg">
    <div class="container">

      <!-- Logo -->
      <a class="navbar-brand" href="#hero">
        Chhorn<span> Vuthy</span>
      </a>

      <!-- Mobile toggle -->
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navMenu"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <!-- Links -->
      <div class="collapse navbar-collapse" id="navMenu">
        <ul class="navbar-nav ms-auto align-items-lg-center">
          <li class="nav-item">
            <a class="nav-link" href="#about">About</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#skills">Skills</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#projects">Projects</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#experience">Experience</a>
          </li>
          <li class="nav-item ms-2 mt-2 mt-lg-0">
            <a class="btn btn-main" href="#contact">Contact</a>
          </li>
        </ul>
      </div>

    </div>
  </nav>
</template>

<script>
export default {
  name: 'NavBar'
}
</script>

<style scoped>
.navbar {
  background-color: #111128 !important;
  border-bottom: 1px solid #2a2a50;
  padding: 14px 0;
  position: sticky;
  top: 0;
  z-index: 999;
}

.navbar-brand {
  font-size: 22px;
  font-weight: 700;
  color: #ffffff !important;
  letter-spacing: 1px;
}

.navbar-brand span {
  color: #7c6ff7;
}

.nav-link {
  color: #aaaacc !important;
  font-size: 15px;
  margin-left: 6px;
  transition: color 0.2s;
}

.nav-link:hover {
  color: #ffffff !important;
}

.navbar-toggler {
  border-color: #7c6ff7;
}

.navbar-toggler-icon {
  filter: invert(1);
}
</style>
