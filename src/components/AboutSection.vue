<template>
  <section id="about">
    <div class="container">
      <div class="row align-items-center g-5">
        <!-- Photo -->
        <div class="col-lg-4 col-md-5 fade-up" ref="col1">
          <div class="about-photo-placeholder" key="photo">
            <img
              src="/src/assets/img/professoinal.png"
              alt="Chhorn Vuthy"
              class="about-photo"
            />
          </div>
        </div>

        <!-- Text -->
        <div class="col-lg-8 col-md-7 fade-up" ref="col2">
          <span class="section-label">About me</span>
          <h2 class="section-title">{{ title }}</h2>

          <p
            v-for="(paragraph, index) in paragraphs"
            :key="index"
            class="about-para"
          >
            {{ paragraph }}
          </p>

          <!-- Tags -->
          <div class="about-tags">
            <span v-for="tag in tags" :key="tag" class="about-tag">
              {{ tag }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "AboutSection",

  data() {
    return {
      title: "Who I Am",
      paragraphs: [

        "I’m Chhorn Vuthy, a Year 4 Computer Science and Engineering student at ACLEDA University of Business, currently pursuing my Bachelor’s degree. I am an aspiring Full-Stack Developer with a strong passion for building modern web applications and solving real-world problems through technology.",

        "I enjoy creating user-friendly and scalable applications using technologies such as Vue.js, JavaScript, Node.js, Express.js, and MySQL. Through academic and personal projects, I have gained experience in frontend development, REST API development, database design, authentication systems, and deploying web applications.",

        "I am a fast learner who enjoys exploring new technologies, improving my skills, and collaborating with others to create meaningful solutions. I believe continuous learning and adaptability are essential for growth in the technology field.",

        "Beyond software development, I am interested in entrepreneurship and innovation. My goal is to combine my technical knowledge and problem-solving skills to build useful products that create value and make a positive impact.",
      ],
      tags: [
        "Vue.js",
        "React.js",
        "Node.js",
        "Express.js",
        "MySQL",
        "REST API",
        "JavaScript",
        "Git",
        "Responsive Design",
      ],
    };
  },

  mounted() {
    this.observeFade([this.$refs.col1, this.$refs.col2]);
  },

  methods: {
    observeFade(elements) {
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

      elements.forEach((el) => {
        if (el) observer.observe(el);
      });
    },
  },
};
</script>

<style scoped>
#about {
  padding: 90px 0;
  background-color: #0d0d1a;
}

.about-photo {
  width: 100%;
  aspect-ratio: 2 / 3;
  object-fit: cover;
  border-radius: 12px;
  border: 1px solid #2a2a50;
}

.about-photo-placeholder {
  width: 100%;
  aspect-ratio: 2 / 3;
  background-color: #14142b;
  border: 1px solid #2a2a50;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: #444466;
  font-size: 13px;
  text-align: center;
  padding: 20px;
}

.placeholder-icon {
  font-size: 64px;
  opacity: 0.2;
}

.about-para {
  color: #888899;
  font-size: 15px;
  line-height: 1.85;
  margin-bottom: 14px;
}

.about-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 20px;
}

.about-tag {
  font-size: 12px;
  padding: 5px 14px;
  border-radius: 20px;
  border: 1px solid #2a2a50;
  background-color: #14142b;
  color: #aaaacc;
}
</style>
