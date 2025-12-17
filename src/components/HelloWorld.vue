<template>
  
  <div v-if="loading" class="preloader">
    <div class="spinner"></div>
  </div>

  <div v-else class="layout">
    
    <aside class="sidebar">
      <h2 class="logo">Portfolio</h2>

      <ul class="menu">
        <li @click="setSection('home')" :class="{ active: activeSection === 'home' }">
          Home
        </li>
        <li @click="setSection('projects')" :class="{ active: activeSection === 'projects' }">
          Projects
        </li>
        <li @click="setSection('testimonials')" :class="{ active: activeSection === 'testimonials' }">
          Testimonials
        </li>
        <li @click="setSection('contact')" :class="{ active: activeSection === 'contact' }">
          Contact
        </li>
      </ul>
    </aside>

  
    <main class="content">
      <section class="hero">
        
        <div v-if="activeSection === 'home'" class="fade-in">
          <h1>Hi, I’m <span class="highlight">LOBE MANGA BELL CEDRIC</span></h1>
          <p class="tagline">Software Engineer ETHUSIAST</p>

          <div class="skills">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" />
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" />
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" />
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" />
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" />
          </div>
        </div>

        
        <div v-if="activeSection === 'projects'" class="fade-in">
          <h2>Projects</h2>
          <div class="grid">
            <div v-for="project in projects" :key="project.title" class="card">
              <img :src="project.image" />
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
            </div>
          </div>
        </div>

        
        <div v-if="activeSection === 'testimonials'" class="fade-in">
          <h2>Testimonials</h2>
          <div class="grid">
            <div v-for="test in testimonials" :key="test.name" class="card">
              <img :src="test.image" class="avatar" />
              <h3>{{ test.name }}</h3>
              <small>{{ test.role }}</small>
              <p>"{{ test.message }}"</p>
            </div>
          </div>
        </div>

        <!-- CONTACT -->
        <div v-if="activeSection === 'contact'" class="fade-in">
          <h2>Contact Me</h2>
          <form @submit.prevent="submitForm" class="contact-form">
            <input type="text" v-model="form.name" placeholder="Your Name" />
            <input type="email" v-model="form.email" placeholder="Your Email" />
            <textarea v-model="form.message" placeholder="Your Message"></textarea>
            <button type="submit">Send Message</button>
            <p v-if="error" class="error">{{ error }}</p>
            <p v-if="success" class="success">Message sent successfully!</p>
          </form>
        </div>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: "Portfolio",
  data() {
    return {
      loading: true,
      activeSection: "home",
      error: "",
      success: false,
      form: { name: "", email: "", message: "" },
      projects: [
        { title: "Restaurant App", description: "Food ordering system", image: "https://via.placeholder.com/300" },
        { title: "E-Commerce Platform", description: "Online shopping app", image: "https://via.placeholder.com/300" },
        { title: "INVENTORY Management", description: " INVENTORY management system", image: "https://via.placeholder.com/300" },
        { title: "AI Chatbot", description: "Customer support chatbot", image: "https://via.placeholder.com/300" }
      ],
      testimonials: [
        { name: "ZE JOHN", role: "Manager", message: "Great developer!", image: "https://via.placeholder.com/100" },
        { name: "EPOLLE JANE", role: "Founder", message: "Very reliable!", image: "https://via.placeholder.com/100" },
        { name: "MikE MAIGAN", role: "CTO", message: "Excellent work!", image: "https://via.placeholder.com/100" }
      ]
    };
  },
  mounted() {
    setTimeout(() => (this.loading = false), 1500);
  },
  methods: {
    setSection(section) {
      this.activeSection = section;
      this.error = "";
      this.success = false;
    },
    submitForm() {
      if (!this.form.name || !this.form.email || !this.form.message) {
        this.error = "All fields are required.";
        return;
      }
      this.success = true;
      this.form = { name: "", email: "", message: "" };
    }
  }
};
</script>

<style>

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Inter", "Segoe UI", sans-serif;
}

body {
  background: radial-gradient(circle at top left, #1b2b3a, #0b1118);
  color: #e5e7eb;
}


.layout {
  display: flex;
  min-height: 100vh;
}


.sidebar {
  width: 280px;
  height: 100vh;
  position: fixed;
  padding: 50px 30px;
  background: linear-gradient(180deg, #0f172a, #020617);
  border-right: 1px solid rgba(255, 255, 255, 0.08);
}

.logo {
  font-size: 1.9rem;
  font-weight: 700;
  text-align: left;
  margin-bottom: 60px;
  letter-spacing: 1px;
  background: linear-gradient(90deg, #38bdf8, #4ade80);
  
  color: transparent;
}


.menu {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.menu li {
  padding: 14px 20px;
  border-radius: 14px;
  cursor: pointer;
  font-size: 0.95rem;
  letter-spacing: 0.5px;
  background: rgba(255, 255, 255, 0.04);
  transition: all 0.35s ease;
}

.menu li:hover {
  background: rgba(56, 189, 248, 0.15);
  transform: translateX(6px);
}

.menu li.active {
  background: linear-gradient(90deg, #38bdf8, #4ade80);
  color: #020617;
  font-weight: 600;
  box-shadow: 0 15px 35px rgba(56, 189, 248, 0.35);
}


.content {
  margin-left: 280px;
  width: calc(100% - 280px);
  padding: 80px 60px;
}

.hero {
  min-height: calc(100vh - 160px);
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero > div {
  width: 100%;
  max-width: 1100px;
}


h1 {
  font-size: 3.2rem;
  font-weight: 700;
  margin-bottom: 10px;
}

.highlight {
  
  
  color: white;
}

.tagline {
  font-size: 1.1rem;
  opacity: 0.8;
  margin-bottom: 45px;
}


.skills {
  display: flex;
  gap: 22px;
  flex-wrap: wrap;
}

.skills img {
  width: 56px;
  padding: 14px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
  animation: float 3.5s ease-in-out infinite;
}


.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 35px;
  margin-top: 40px;
}

.card {
  padding: 26px;
  border-radius: 22px;
  background: linear-gradient(
    145deg,
    rgba(255, 255, 255, 0.08),
    rgba(255, 255, 255, 0.02)
  );
  box-shadow:
    0 20px 40px rgba(0, 0, 0, 0.35),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
  transition: all 0.45s ease;
}

.card:hover {
  transform: translateY(-14px);
  box-shadow: 0 35px 70px rgba(0, 0, 0, 0.5);
}

.card img {
  width: 100%;
  border-radius: 16px;
  margin-bottom: 18px;
}

/* =========================
   TESTIMONIAL AVATAR
========================= */
.avatar {
  width: 72px;
  height: 72px;
  border-radius: 50%;
  border: 3px solid #38bdf8;
  margin-bottom: 12px;
}


.contact-form {
  max-width: 460px;
  margin: 0 auto;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 14px 16px;
  margin-bottom: 18px;
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(255, 255, 255, 0.05);
  color: #e5e7eb;
  outline: none;
}

.contact-form textarea {
  min-height: 130px;
  resize: none;
}

.contact-form button {
  width: 100%;
  padding: 15px;
  border-radius: 16px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  letter-spacing: 0.5px;
  background: linear-gradient(90deg, #38bdf8, #4ade80);
  color: #020617;
  transition: transform 0.3s ease;
}

.contact-form button:hover {
  transform: scale(1.04);
}

.error {
  margin-top: 10px;
  color: #fb7185;
}
.success {
  margin-top: 10px;
  color: #4ade80;
}


.preloader {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.spinner {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: 5px solid rgba(255, 255, 255, 0.15);
  border-top: 5px solid #38bdf8;
  animation: spin 1s linear infinite;
}


.fade-in {
  animation: fadeUp 0.7s ease;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-14px); }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}


@media (max-width: 900px) {
  .sidebar {
    width: 110px;
    padding: 40px 15px;
  }

  .logo {
    font-size: 1.2rem;
    text-align: center;
  }

  .menu li {
    text-align: center;
    padding: 12px;
    font-size: 0.8rem;
  }

  .content {
    margin-left: 110px;
    width: calc(100% - 110px);
    padding: 50px 30px;
  }
}

@media (max-width: 600px) {
  .sidebar {
    display: none;
  }

  .content {
    margin-left: 0;
    width: 100%;
    padding: 40px 20px;
  }
}
</style>