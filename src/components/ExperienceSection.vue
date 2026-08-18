 <template>
  <section id="experience">
    <div class="container">
      <div class="fade-up mb-5" ref="header">
        <span class="section-label">Career</span>
        <h2 class="section-title">Experience</h2>
      </div>

      <div class="row">
        <div class="col-lg-8 fade-up" ref="timeline">
          <div class="exp-timeline">
            <div
              class="exp-item"
              v-for="job in jobs"
              :key="job.role + job.company"
            >
              <div class="exp-dot"></div>
              <div class="exp-card">
                <div class="exp-top">
                  <span class="exp-role">{{ job.role }}</span>
                  <span class="exp-date">{{ job.date }}</span>
                </div>
                <div class="exp-company">{{ job.company }}</div>
                <ul class="exp-list">
                  <li v-for="(point, i) in job.points" :key="i">
                    {{ point }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "ExperienceSection",

  data() {
    return {
      jobs: [
        {
          role: "Full-Stack Developer",
          company: "Pteas Yerng - Rental Management System",
          date: "2026 - Present",
          points: [
            "Built a full-stack rental management platform using Node.js, Express.js, MySQL, and Vue.js.",
            "Developed RESTful APIs for tenants, rooms, invoices, payments, and maintenance management.",
            "Integrated Telegram Bot notifications for automated invoice reminders and tenant communication.",
          ],
        },

        {
          role: "Frontend Developer",
          company: "Quick Rent Application",
          date: "2026",
          points: [
            "Created a responsive rental booking interface using Vue.js, Vite, and Pinia.",
            "Implemented reusable components and state management for better application structure.",
            "Improved user experience with clean UI design and smooth interactions.",
          ],
        },

        {
          role: "Backend Developer",
          company: "Pteas Yerng - Rental Management System",
          date: "2025 - 2026",
          points: [
            "Designed and developed REST APIs using Node.js and Express.js.",
            "Worked with MySQL database design, relationships, and query optimization.",
            "Applied authentication, validation, and security practices for backend services.",
          ],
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
    if (this.$refs.timeline) observer.observe(this.$refs.timeline);
  },
};
</script>

<style scoped>
#experience {
  padding: 90px 0;
  background-color: #111128;
}

.exp-timeline {
  position: relative;
  padding-left: 36px;
}

.exp-timeline::before {
  content: "";
  position: absolute;
  left: 7px;
  top: 10px;
  bottom: 10px;
  width: 1px;
  background-color: #2a2a50;
}

.exp-item {
  position: relative;
  margin-bottom: 30px;
}

.exp-item:last-child {
  margin-bottom: 0;
}

.exp-dot {
  position: absolute;
  left: -36px;
  top: 6px;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background-color: #111128;
  border: 2px solid #7c6ff7;
}

.exp-card {
  background-color: #14142b;
  border: 1px solid #2a2a50;
  border-radius: 12px;
  padding: 24px;
  transition: border-color 0.2s;
}

.exp-card:hover {
  border-color: #7c6ff7;
}

.exp-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 6px;
}

.exp-role {
  font-size: 17px;
  font-weight: 600;
  color: #ffffff;
}

.exp-date {
  font-size: 12px;
  color: #aaaacc;
  background-color: #1a1a35;
  border: 1px solid #2a2a50;
  border-radius: 20px;
  padding: 3px 12px;
}

.exp-company {
  font-size: 13px;
  color: #7c6ff7;
  margin-bottom: 12px;
}

.exp-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.exp-list li {
  font-size: 14px;
  color: #777788;
  line-height: 1.7;
  padding-left: 18px;
  position: relative;
  margin-bottom: 5px;
}

.exp-list li::before {
  content: "→";
  position: absolute;
  left: 0;
  color: #7c6ff7;
  font-size: 12px;
}
</style>
