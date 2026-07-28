<template>
  <section id="contact">
    <div class="container">
      <div class="text-center mb-5">
        <span class="section-label">CONTACT</span>
        <h2 class="section-title">Contact Me</h2>

        <p class="section-subtitle">
          Have a project in mind or just want to say hello? I'd love to hear
          from you.
        </p>
      </div>

      <div class="contact-wrapper" ref="box">
        <!-- Left -->
        <div class="contact-info">
          <h3>Let's Connect</h3>

          <p>
            I'm currently looking for internship and junior developer
            opportunities. Feel free to contact me anytime.
          </p>

          <div class="info-item">
            <i class="bi bi-geo-alt"></i>
            <div>
              <h5>Location</h5>
              <span>Phnom Penh, Cambodia</span>
            </div>
          </div>

          <div class="info-item">
            <i class="bi bi-envelope"></i>
            <div>
              <h5>Email</h5>
              <span>vuthychhorn094@email.com</span>
            </div>
          </div>

          <div class="info-item">
            <i class="bi bi-telephone"></i>
            <div>
              <h5>Phone</h5>
              <span>+855 88 70 54 507</span>
            </div>
          </div>

          <div class="social-links">
            <a
              v-for="item in links"
              :key="item.label"
              :href="item.url"
              target="_blank"
            >
              <i :class="item.icon"></i>
            </a>
          </div>
        </div>

        <!-- Right -->
        <form
          class="contact-form"
          action="https://formsubmit.co/vuthychhorn094@gmail.com"
          method="POST"
        >
          <input type="hidden" name="_captcha" value="false" />
          <input type="hidden" name="_subject" value="New Portfolio Contact" />
          <input type="hidden" name="_template" value="table" />

          <input type="text" name="name" placeholder="Your full Name" required />

          <input type="email" name="email" placeholder="Your Email Address" required />

          <textarea
            name="message"
            rows="7"
            placeholder="Tell me about your project or opportunity..."
            required
          ></textarea>

          <button type="submit">Send Message</button>
        </form>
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
          icon: "bi bi-facebook",
          label: "Facebook",
          url: "https://www.facebook.com/share/1JiCxPGN1M/?mibextid=wwXIfr",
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

.contact-wrapper {
  display: grid;
  grid-template-columns: 380px 1fr;
  gap: 60px;
  align-items: start;

  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s ease;
}

.contact-wrapper.show {
  opacity: 1;
  transform: translateY(0);
}

.contact-info h3 {
  color: #fff;
  margin-bottom: 20px;
}

.contact-info p {
  color: #9ea0b5;
  margin-bottom: 35px;
  line-height: 1.8;
}

.info-item {
  display: flex;
  gap: 18px;
  margin-bottom: 28px;
}

.info-item i {
  width: 55px;
  height: 55px;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid #2a2a50;
  border-radius: 12px;
  color: #7c6ff7;
  font-size: 22px;
}

.info-item h5 {
  color: white;
  margin-bottom: 4px;
}

.info-item span {
  color: #999;
}

.social-links {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}

.social-links a {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid #2a2a50;
  color: white;
  transition: 0.3s;
}

.social-links a:hover {
  background: #7c6ff7;
  border-color: #7c6ff7;
  transform: translateY(-5px);
}

.contact-form {
  background: #111128;
  padding: 35px;
  border-radius: 18px;
  border: 1px solid #2a2a50;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  background: #0d0d1a;
  border: 1px solid #2a2a50;
  color: white;
  padding: 16px;
  border-radius: 10px;
  margin-bottom: 20px;
  outline: none;
}

.contact-form input:focus,
.contact-form textarea:focus {
  border-color: #7c6ff7;
}

.contact-form button {
  background: #7c6ff7;
  color: white;
  border: none;
  padding: 15px 35px;
  border-radius: 10px;
  font-weight: 600;
  transition: 0.3s;
}

.contact-form button:hover {
  background: #6958f3;
  transform: translateY(-3px);
}

@media (max-width: 992px) {
  .contact-wrapper {
    grid-template-columns: 1fr;
  }
}
</style>
