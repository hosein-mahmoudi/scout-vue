<template>
  <div class="index-page">
    <HeaderPage />
    <main class="main">
      <HeroSection />
      <AboutSection />
      <StatsSection />
      <ServiceSection />
      <ClientSection />
      <TestmonialSection />
      <WorkSection />
      <FaqSection />
      <CallSection />
      <TeamSection />
      <ContactSection />
    </main>
    <FooterSection />
  </div>
</template>

<script>
import { onMounted, onUnmounted } from "vue";

import HeaderPage from "./components/HeaderPage.vue";
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import StatsSection from "./components/StatsSection.vue";
import ServiceSection from "./components/ServiceSection.vue";
import ClientSection from "./components/ClientSection.vue";
import TestmonialSection from "./components/TestmonialSection.vue";
import WorkSection from "./components/WorkSection.vue";
import FaqSection from "./components/FaqSection.vue";
import CallSection from "./components/CallSection.vue";
import TeamSection from "./components/TeamSection.vue";
import ContactSection from "./components/ContactSection.vue";
import FooterSection from "./components/FooterSection.vue";

import "@/assets/vendor/bootstrap-icons/bootstrap-icons.css";
import "@/assets/css/main.css";
import "@/assets/vendor/aos/aos.css";
import "@/assets/vendor/swiper/swiper-bundle.min.css";

export default {
  name: "App",
  components: {
    HeaderPage,
    HeroSection,
    AboutSection,
    StatsSection,
    ServiceSection,
    ClientSection,
    TestmonialSection,
    WorkSection,
    FaqSection,
    CallSection,
    TeamSection,
    ContactSection,
    FooterSection,
  },
  setup() {
    const scrollSpy = () => {
      const navLinks = document.querySelectorAll(".navmenu a");
      const position = window.scrollY + 200;

      navLinks.forEach((link) => {
        if (!link.hash) return;

        const section = document.querySelector(link.hash);
        if (!section) return;

        const top = section.offsetTop;
        const bottom = top + section.offsetHeight;

        if (position >= top && position <= bottom) {
          document.querySelectorAll(".navmenu a.active").forEach((a) =>
            a.classList.remove("active")
          );
          link.classList.add("active");
        }
      });
    };

    onMounted(() => {
      window.addEventListener("scroll", scrollSpy);
      window.addEventListener("load", scrollSpy);
    });

    onUnmounted(() => {
      window.removeEventListener("scroll", scrollSpy);
      window.removeEventListener("load", scrollSpy);
    });
  },
};
</script>

<style></style>
