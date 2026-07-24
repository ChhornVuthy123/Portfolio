<template>
  <section id="projects">
    <div class="container">
      <div class="fade-up mb-5" ref="header">
        <span class="section-label">Portfolio</span>
        <h2 class="section-title">Featured Projects</h2>
      </div>

<div class="fade-up" ref="grid">

  <Swiper
    :modules="modules"
    :slides-per-view="1"
    :space-between="25"
    :loop="true"
    :autoplay="{
      delay: 2500,
      disableOnInteraction: false
    }"
    :breakpoints="{
      768: {
        slidesPerView: 2
      },
      992: {
        slidesPerView: 3
      }
    }"
  >

    <SwiperSlide
      v-for="project in projects"
      :key="project.title"
    >
          <div class="project-card">
            <!-- Thumbnail -->
            <div
              class="project-thumbnail"
              :style="{ borderBottomColor: project.accentColor }"
            >
              <img
                :src="project.logo"
                :alt="project.title"
                class="project-logo"
              />
            </div>

            <div class="project-body">
              <!-- Tags -->
              <div class="mb-2">
                <span
                  v-for="tag in project.tags"
                  :key="tag"
                  class="project-tag"
                >
                  {{ tag }}
                </span>
              </div>

              <!-- Title & Desc -->
              <h5 class="project-title">{{ project.title }}</h5>
              <p class="project-desc">{{ project.desc }}</p>

              <!-- Links -->
              <div class="project-links">
                <a
                  :href="project.github"
                  class="project-link-btn"
                  target="_blank"
                >
                  <i class="bi bi-github"></i>
                  GitHub
                </a>

                <a
                  :href="project.live"
                  class="project-link-btn live"
                  target="_blank"
                >
                  <i class="bi bi-box-arrow-up-right"></i>
                  Live Demo
                </a>
              </div>
            </div>
          </div>
        </SwiperSlide>
      </Swiper>
    </div>
    </div>
  </section>
</template>

<script>
import recycleLogo from "@/assets/img/ry.png";
import quickRentLogo from "@/assets/img/qr.png";
import pteasLogo from "@/assets/img/py.png";
import shoesLogo from "@/assets/img/shoes.png";
import { Autoplay } from "swiper/modules";
import { Swiper, SwiperSlide } from "swiper/vue";

import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";

export default {
  name: "ProjectsSection",

  components: {
    Swiper,
    SwiperSlide,
  },

  data() {
    return {
      modules: [Autoplay],

      projects: [
        {
          logo: recycleLogo,
          accentColor: "#28a745",
          tags: ["HTML", "CSS", "Bootstrap"],
          title: "Recycle",
          desc: "A team project focused on promoting recycling awareness...",
          github: "https://github.com/ChhornVuthy123/Recycle",
          live: "https://recycle-livid.vercel.app/",
        },

        {
          logo: quickRentLogo,
          accentColor: "#7c6ff7",
          tags: ["Vue.js", "Pinia", "Bootstrap"],
          title: "Quick Rent",
          desc: "A property rental web application developed with Vue.js...",
          github: "https://github.com/ChhornVuthy123/quick-rent",
          live: "https://quick-rent-omega.vercel.app/",
        },

        {
          logo: pteasLogo,
          accentColor: "#0d6efd",
          tags: ["Node.js", "Express.js", "Vue.js", "MySQL"],
          title: "Pteas-Yerng",
          desc: "A house rental management system...",
          github: "https://github.com/ChhornVuthy123/Pteas-Yerng-Frontend",
          live: "https://web2.pteas-yerng.work.gd/",
        },

        {
          logo: shoesLogo,
          accentColor: "#7c6ff7",
          tags: ["HTML", "CSS", "Bootstrap"],
          title: "Shoes Shop",
          desc: "An e-commerce website for selling shoes...",
          github: "https://github.com/ChhornVuthy123/Shoes",
          live: "https://shoes-shop-eight-eta.vercel.app/",
        },
      ],
    };
  },

  mounted() {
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
  },
};
</script>

<style scoped>
#projects {
  padding: 90px 0;
  background-color: #0d0d1a;
}
:deep(.swiper) {
  padding-bottom: 10px;
}

:deep(.swiper-slide) {
  height: auto;
}

.swiper-slide {
  height: auto;
}

.project-card {
  height: 100%;
}

.project-card {
  background-color: #111128;
  border: 1px solid #2a2a50;
  border-radius: 12px;
  overflow: hidden;
  transition:
    transform 0.2s,
    border-color 0.2s;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: #7c6ff7;
}

.project-thumbnail {
  height: 220px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;

  background:
    radial-gradient(
      circle at center,
      rgba(124, 111, 247, 0.15),
      transparent 70%
    ),
    #14142b;

  border-bottom: 3px solid;
  overflow: hidden;
}

.project-logo {
  width: 85%;
  height: 85%;
  object-fit: contain;

  transition: transform 0.35s ease;

  filter: drop-shadow(0 15px 25px rgba(0, 0, 0, 0.35));
}

.project-card:hover .project-logo {
  transform: scale(1.05);
}
.project-body {
  padding: 20px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.project-tag {
  font-size: 11px;
  padding: 3px 10px;
  border-radius: 20px;
  border: 1px solid #2a2a50;
  background-color: #1a1a35;
  color: #aaaacc;
  font-weight: 500;
  margin-right: 5px;
  margin-bottom: 5px;
  display: inline-block;
}

.project-title {
  font-size: 17px;
  font-weight: 600;
  margin: 10px 0 8px;
  color: #ffffff;
}

.project-desc {
  font-size: 13px;
  color: #777788;
  line-height: 1.7;
  flex: 1;
}

.project-links {
  display: flex;
  gap: 14px;
  margin-top: 18px;
  padding-top: 16px;
  border-top: 1px solid #1f1f3d;
}

.project-link-btn {
  font-size: 12px;
  font-weight: 500;
  color: #aaaacc;
  display: flex;
  align-items: center;
  gap: 5px;
  transition: color 0.2s;
  text-decoration: none;
}

.project-link-btn:hover {
  color: #7c6ff7;
}

.project-link-btn.live {
  color: #7c6ff7;
}

.project-link-btn.live:hover {
  color: #a89ff8;
}
</style>
