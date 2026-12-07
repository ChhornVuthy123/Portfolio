<template>
  <section id="skills">
    <div class="container">
      <div class="fade-up mb-5" ref="header">
        <span class="section-label">What I work with</span>
        <h2 class="section-title">Skills &amp; Technologies</h2>
        <p class="text-secondary">
          A toolkit built from real projects — every skill here I've used to
          ship something.
        </p>
      </div>

      <div class="row g-3 fade-up" ref="grid">
        <div
          class="col-6 col-md-4 col-lg-3"
          v-for="skill in skills"
          :key="skill.name"
        >
          <div class="skill-card">
            <div class="skill-icon" :style="{ backgroundColor: skill.iconBg }">
              <i :class="skill.icon"></i>
            </div>
            <div class="skill-name">{{ skill.name }}</div>
            <div class="skill-level-text">{{ skill.level }}</div>
            <div class="skill-bar-bg">
              <div
                class="skill-bar-fill"
                :style="{ width: skill.animated ? skill.pct + '%' : '0%' }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "SkillsSection",

  data() {
    return {
      skills: [
        {
          name: "HTML5",
          level: "Advanced",
          pct: 82,
          icon: "devicon-html5-plain",
          iconBg: "#fff3e0",
          animated: false,
        },

        {
          name: "CSS3",
          level: "Advanced",
          pct: 82,
          icon: "devicon-css3-plain",
          iconBg: "#e3f2fd",
          animated: false,
        },

        {
          name: "JavaScript",
          level: "Advanced",
          pct: 65,
          icon: "devicon-javascript-plain",
          iconBg: "#fffde7",
          animated: false,
        },

        {
          name: "Vue.js",
          level: "Intermediate",
          pct: 60,
          icon: "devicon-vuejs-plain",
          iconBg: "#e8f5e9",
          animated: false,
        },

        {
          name: "React.js",
          level: "Intermediate",
          pct: 60,
          icon: "devicon-react-original",
          iconBg: "#e3f2fd",
          animated: false,
        },

        {
          name: "Bootstrap",
          level: "Advanced",
          pct: 70,
          icon: "devicon-bootstrap-plain",
          iconBg: "#f3e5f5",
          animated: false,
        },

        {
          name: "Node.js",
          level: "Intermediate",
          pct: 70,
          icon: "devicon-nodejs-plain",
          iconBg: "#e8f5e9",
          animated: false,
        },

        {
          name: "Express.js",
          level: "Intermediate",
          pct: 65,
          icon: "devicon-express-original",
          iconBg: "#eeeeee",
          animated: false,
        },

        {
          name: "PHP",
          level: "basic",
          pct: 40,
          icon: "devicon-php-plain",
          iconBg: "#e8f5e9",
          animated: false,
        },

        {
          name: "Django",
          level: "Intermediate",
          pct: 50,
          icon: "devicon-django-plain",
          iconBg: "#e8f5e9",
          animated: false,
        },

        {
          name: "MySQL",
          level: "Intermediate",
          pct: 70,
          icon: "devicon-mysql-plain",
          iconBg: "#e3f2fd",
          animated: false,
        },

        {
          name: "SQL Server",
          level: "Intermediate",
          pct: 60,
          icon: "devicon-sqldeveloper-plain",
          iconBg: "#e3f2fd",
          animated: false,
        },

        {
          name: "Git & GitHub",
          level: "Intermediate",
          pct: 70,
          icon: "devicon-github-original",
          iconBg: "#f5f5f5",
          animated: false,
        },

        {
          name: "Linux",
          level: "Intermediate",
          pct: 60,
          icon: "devicon-linux-plain",
          iconBg: "#f5f5f5",
          animated: false,
        },

        {
          name: "Docker",
          level: "Basic",
          pct: 40,
          icon: "devicon-docker-plain",
          iconBg: "#e3f2fd",
          animated: false,
        },

        {
          name: "CI/CD",
          level: "Basic",
          pct: 40,
          icon: "bi bi-arrow-repeat",
          iconBg: "#ede7f6",
          animated: false,
        },

        {
          name: "UX/UI Design",
          level: "Intermediate",
          pct: 70,
          icon: "bi bi-palette-fill",
          iconBg: "#ede7f6",
          animated: false,
        },

        {
          name: "Cyber Security",
          level: "Basic",
          pct: 40,
          icon: "bi bi-shield-fill-check",
          iconBg: "#ede7f6",
          animated: false,
        },
      ],
    };
  },

  mounted() {
    // Fade-in for header and grid
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("show");
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.1 },
    );

    if (this.$refs.header) observer.observe(this.$refs.header);
    if (this.$refs.grid) observer.observe(this.$refs.grid);

    // Animate skill bars
    const barObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            // Animate each skill bar with a small delay
            this.skills.forEach((skill, i) => {
              setTimeout(() => {
                skill.animated = true;
              }, i * 80);
            });
            barObserver.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.3 },
    );

    if (this.$refs.grid) barObserver.observe(this.$refs.grid);
  },
};
</script>

<style scoped>
#skills {
  padding: 90px 0;
  background-color: #111128;
}

.skill-card {
  background-color: #14142b;
  border: 1px solid #2a2a50;
  border-radius: 12px;
  padding: 20px;
  transition: border-color 0.2s;
  height: 100%;
}

.skill-card:hover {
  border-color: #7c6ff7;
}
.skill-icon {
  width: 48px;
  height: 48px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 14px;
}

.skill-icon i {
  font-size: 32px;
  color: #7c6ff7;
}

.skill-name {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 4px;
  color: #eeeeee;
}

.skill-level-text {
  font-size: 12px;
  color: #666680;
  margin-bottom: 10px;
}

.skill-bar-bg {
  height: 4px;
  background-color: #1f1f3d;
  border-radius: 4px;
  overflow: hidden;
}

.skill-bar-fill {
  height: 100%;
  background-color: #7c6ff7;
  border-radius: 4px;
  transition: width 1s ease;
}
</style>
