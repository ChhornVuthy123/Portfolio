<template>
  <section id="hero">
    <div class="hero-bg-circle"></div>

    <div class="container">
      <div class="row">
        <div class="col-lg-8 fade-up" ref="heroContent">
          <!-- Badge -->
          <div class="hero-badge">
            <span class="hero-dot"></span>
            {{ badge }}
          </div>

          <!-- Name -->
          <h1 class="hero-title">
            Hi, I'm <br />
            <span class="accent">{{ name }}</span>
          </h1>

          <!-- Role -->
          <p class="hero-role">
            <span class="typing">{{ currentRole }}</span>
            <span class="cursor">|</span>
          </p>

          <!-- Bio -->
          <p class="hero-bio">{{ bio }}</p>

          <!-- Buttons -->
          <div class="d-flex gap-3 flex-wrap">
            <a href="#projects" class="btn btn-main">View my work</a>
            <a href="#contact" class="btn btn-outline-main">Get in touch</a>
          </div>

          <!-- Stats -->
          <div class="hero-stats">
            <div v-for="stat in stats" :key="stat.label">
              <div class="stat-number">{{ stat.number }}</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "HeroSection",

  data() {
    return {
      badge: "Available for new opportunities",
      name: "Chhorn Vuthy",

      roles: [
        "Full-Stack Developer",
        "Frontend Developer",
        "Backend Developer",
        "Web Developer",
        "Software Engineer",
      ],

      currentRole: "",
      roleIndex: 0,
      charIndex: 0,
      isDeleting: false,

      bio: "I enjoy turning ideas into responsive and user-friendly web applications. I love learning new technologies, improving my coding skills, and building projects that solve real-world problems.",

      stats: [
        // { number: "1+", label: "Years Project Experience" },
        { number: "6+", label: "Projects Built" },
        { number: "10+", label: "Technologies" },
        { number: "100%", label: "Passion for Learning" },
      ],
    };
  },

mounted() {
  setTimeout(() => {
    if (this.$refs.heroContent) {
      this.$refs.heroContent.classList.add("show");
    }
  }, 100);

  this.typeRole();
},

methods: {
  typeRole() {
    const current = this.roles[this.roleIndex];

    if (!this.isDeleting) {
      this.currentRole = current.substring(0, this.charIndex + 1);
      this.charIndex++;

      if (this.charIndex === current.length) {
        this.isDeleting = true;
        setTimeout(this.typeRole, 1500);
        return;
      }
    } else {
      this.currentRole = current.substring(0, this.charIndex - 1);
      this.charIndex--;

      if (this.charIndex === 0) {
        this.isDeleting = false;
        this.roleIndex = (this.roleIndex + 1) % this.roles.length;
      }
    }

    setTimeout(this.typeRole, this.isDeleting ? 50 : 100);
  }
}
};
</script>

<style scoped>
#hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #0d0d1a 0%, #1a1640 60%, #0d0d1a 100%);
  padding: 100px 0 60px;
  position: relative;
  overflow: hidden;
}

.hero-bg-circle {
  position: absolute;
  width: 500px;
  height: 500px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(124, 111, 247, 0.12) 0%,
    transparent 70%
  );
  top: -100px;
  right: -100px;
  pointer-events: none;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background-color: #1a1a35;
  border: 1px solid #2e2e5e;
  border-radius: 30px;
  padding: 6px 16px;
  font-size: 13px;
  color: #aaaacc;
  margin-bottom: 24px;
}

.hero-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: #4ade80;
  animation: blink 2s infinite;
  display: inline-block;
}

@keyframes blink {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
}

.hero-title {
  font-size: 60px;
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -1px;
  margin-bottom: 14px;
}

.accent {
  color: #7c6ff7;
}

.hero-role {
  font-size: 22px;
  color: #aaaacc;
  margin-bottom: 20px;
  font-weight: 400;
}

.hero-bio {
  font-size: 16px;
  color: #888899;
  line-height: 1.8;
  max-width: 550px;
  margin-bottom: 36px;
}

.hero-stats {
  display: flex;
  gap: 40px;
  margin-top: 50px;
  padding-top: 30px;
  border-top: 1px solid #1f1f3d;
  flex-wrap: wrap;
}

.stat-number {
  font-size: 32px;
  font-weight: 700;
  color: #ffffff;
}

.stat-label {
  font-size: 13px;
  color: #666680;
  margin-top: 4px;
}
.typing {
  background: linear-gradient(
    90deg,
    #8b5cf6,
    #6366f1,
    #06b6d4,
    #22c55e,
    #f59e0b,
    #ec4899
  );
  background-size: 400% 400%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: gradientMove 8s linear infinite;
  font-weight: 700;
}
.cursor {
  color: #8b5cf6;
  font-weight: 300;
  animation: blinkCursor 0.8s steps(1) infinite;
}
@keyframes gradientMove {
  0% {
    background-position: 0% 50%;
  }

  100% {
    background-position: 400% 50%;
  }
}

@keyframes blinkCursor {
  50% {
    opacity: 0;
  }
}
@media (max-width: 768px) {
  .hero-title {
    font-size: 38px;
  }

  .hero-role {
    font-size: 20px;
    min-height: 32px;
  }

  .hero-bio {
    font-size: 15px;
  }

  .hero-stats {
    gap: 24px;
  }
}

</style>
