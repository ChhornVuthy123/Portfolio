<template>
  <section id="contact">
    <div class="container">
      <div class="contact-box fade-up" ref="box">
        <div class="contact-glow"></div>

        <span class="section-label d-flex justify-content-center"
          >Let's talk</span
        >
        <h2>
          Ready to build <br />
          something great?
        </h2>
        <p>{{ subtext }}</p>

        <!-- Social links -->
        <a
          v-for="link in links"
          :key="link.label"
          :href="link.url"
          target="_blank"
          class="contact-icon-btn"
        >
          <i :class="link.icon"></i>
          <span>{{ link.label }}</span>
        </a>

        <!-- Email -->
        <a :href="'mailto:' + email" class="contact-email">
          {{ email }}
        </a>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "ContactSection",

  data() {
    return {
      subtext:
        "I'm open to full-time roles, freelance projects, and collaborations. Feel free to reach out — I reply fast.",
      links: [
        {
          icon: "bi bi-github",
          label: "GitHub",
          url: "https://github.com/ChhornVuthy123",
        },
        {
          icon: "bi bi-linkedin",
          label: "LinkedIn",
          url: "https://linkedin.com/in/chhorn-vuthy-a0b624422",
        },
        {
          icon: "bi bi-telegram",
          label: "Telegram",
          url: "https://t.me/Chhorn_Vuthy",
        },
        {
          icon: "bi bi-envelope-fill",
          label: "Email",
          url: "mailto:vuthychhorn094@email.com",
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

    if (this.$refs.box) observer.observe(this.$refs.box);
  },
};
</script>

<style scoped>
#contact {
  padding: 90px 0;
  background-color: #0d0d1a;
}

.contact-box {
  background-color: #111128;
  border: 1px solid #2a2a50;
  border-radius: 16px;
  padding: 60px 40px;
  text-align: center;
  max-width: 700px;
  margin: 0 auto;
  position: relative;
  overflow: hidden;
}

.contact-glow {
  position: absolute;
  top: -80px;
  left: 50%;
  transform: translateX(-50%);
  width: 350px;
  height: 350px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(124, 111, 247, 0.1) 0%,
    transparent 70%
  );
  pointer-events: none;
}

h2 {
  font-size: 38px;
  font-weight: 700;
  margin-bottom: 12px;
  position: relative;
  color: #ffffff;
}

p {
  color: #777788;
  font-size: 15px;
  margin-bottom: 32px;
  position: relative;
}

.contact-icons {
  display: flex;
  justify-content: center;
  gap: 14px;
  flex-wrap: wrap;
  margin-bottom: 30px;
  position: relative;
}

.contact-icon-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  border-radius: 12px;
  border: 1px solid #2a2a50;
  background: rgba(255,255,255,.03);
  color: #d4d4e8;
  text-decoration: none;
  transition: .35s;
}
.contact-icon-btn i{
  font-size:20px;
}

.contact-icon-btn:hover{
  transform: translateY(-5px);
  border-color:#7c6ff7;
  color:#7c6ff7;
  box-shadow:0 12px 30px rgba(124,111,247,.25);
}

.contact-email {
  font-size: 22px;
  font-weight: 600;
  color: #7c6ff7;
  position: relative;
  transition: color 0.2s;
  text-decoration: none;
}

.contact-email:hover {
  color: #a89ff8;
}

@media (max-width: 768px) {
  .contact-box {
    padding: 40px 20px;
  }
  h2 {
    font-size: 28px;
  }
}
</style>
