<template>
  <!-- Preloader -->
  <div v-if="loading" class="preloader">
    <div class="spinner"></div>
  </div>

  <!-- Main Content -->
  <div v-else class="app">
    <!-- Navbar -->
    <nav class="navbar">
      <div class="logo">MyPortfolio</div>
      <ul class="nav-links">
        <li @click="setSection('home')" :class="{ active: activeSection === 'home' }">Home</li>
        <li @click="setSection('projects')" :class="{ active: activeSection === 'projects' }">Projects</li>
        <li @click="setSection('testimonials')" :class="{ active: activeSection === 'testimonials' }">Testimonials</li>
        <li @click="setSection('contact')" :class="{ active: activeSection === 'contact' }">Contact</li>
      </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
      <!-- HOME -->
      <div v-if="activeSection === 'home'" class="fade-in">
        <h1>Hi, I’m <span class="highlight">AROGA ANDRE AVELLIN JUNIOR</span></h1>
        <p class="tagline">Software Engineer • Web & Mobile Developer</p>

        <div class="skills">
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" />
        </div>
      </div>

      <!-- PROJECTS -->
      <div v-if="activeSection === 'projects'" class="fade-in">
        <h2>Projects</h2>
        <div class="grid">
          <div v-for="project in projects" :key="project.title" class="card">
            <img :src="project.image" alt="project" />
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
          </div>
        </div>
      </div>

      <!-- TESTIMONIALS -->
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
      form: {
        name: "",
        email: "",
        message: ""
      },
      projects: [
        {
          title: "Restaurant App",
          description: "Food ordering and management system.",
          image: "https://via.placeholder.com/300"
        },
        {
          title: "E-Commerce Platform",
          description: "Online shopping web application.",
          image: "https://via.placeholder.com/300"
        },
        {
          title: "School Management System",
          description: "Student and staff management system.",
          image: "https://via.placeholder.com/300"
        },
        {
          title: "Customer Support Chatbot",
          description: "AI-based customer service solution.",
          image: "https://via.placeholder.com/300"
        }
      ],
      testimonials: [
        {
          name: "Natchop Siewe",
          role: "Senior developper",
          message: "Very professional and reliable developer.",
          image: "https://via.placeholder.com/100"
        },
        {
          name: "Sama Anthoniio",
          role: "junior developper",
          message: "Delivered high-quality work on time.",
          image: "https://via.placeholder.com/100"
        },
        {
          name: "Njume Dario",
          role: "CTO",
          message: "Great problem-solving skills and communication.",
          image: "https://via.placeholder.com/100"
        }
      ]
    };
  },
  mounted() {
    setTimeout(() => {
      this.loading = false;
    }, 1500);
  },
  methods: {
    setSection(section) {
      this.activeSection = section;
      this.success = false;
      this.error = "";
    },
    submitForm() {
      if (!this.form.name || !this.form.email || !this.form.message) {
        this.error = "All fields are required.";
        return;
      }
      this.error = "";
      this.success = true;
      this.form = { name: "", email: "", message: "" };
    }
  }
};
</script>

<style>
/* RESET */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Segoe UI", sans-serif;
}

/* PRELOADER */
.preloader {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #ddd;
  border-top: 5px solid #42b883;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

/* NAVBAR */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  background: #111;
  color: #fff;
  padding: 15px 40px;
  display: flex;
  justify-content: space-between;
  z-index: 1000;
}
.nav-links {
  display: flex;
  list-style: none;
  gap: 20px;
}
.nav-links li {
  cursor: pointer;
}
.nav-links li.active,
.nav-links li:hover {
  color: #42b883;
}

/* HERO */
.hero {
  min-height: 100vh;
  padding-top: 120px;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}
.highlight {
  color: #42b883;
}

/* SKILLS */
.skills {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}
.skills img {
  width: 50px;
  animation: bounce 2s infinite;
}

/* GRID & CARDS */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 30px;
}
.card {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  transition: transform 0.3s;
}
.card:hover {
  transform: translateY(-10px);
}
.card img {
  width: 100%;
  border-radius: 10px;
}
.avatar {
  width: 80px;
  border-radius: 50%;
}

/* FORM */
.contact-form {
  max-width: 400px;
  margin: auto;
}
.contact-form input,
.contact-form textarea {
  width: 100%;
  margin-bottom: 15px;
  padding: 10px;
}
.contact-form button {
  padding: 10px;
  background: #42b883;
  border: none;
  color: #fff;
  cursor: pointer;
}

/* FEEDBACK */
.error {
  color: red;
}
.success {
  color: green;
}

/* ANIMATIONS */
.fade-in {
  animation: fade 0.6s ease-in;
}
@keyframes fade {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>