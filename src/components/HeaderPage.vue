<template>
  <header id="header" class="header d-flex align-items-center sticky-top">
    <div class="container-fluid container-xl position-relative d-flex align-items-center">
      <a href="index.html" class="logo d-flex align-items-center me-auto">
        <h1 class="sitename">Scout</h1>
      </a>

      <nav
        id="navmenu"
        class="navmenu"
        :class="{ 'mobile-nav-active': isMobileNavActive }"
      >
        <ul>
          <li><a href="#hero" class="active">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#team">Team</a></li>
          <li class="dropdown">
            <a href="#">
              <span>Dropdown</span>
              <i class="bi bi-chevron-down toggle-dropdown"></i>
            </a>
            <ul>
              <li><a href="#dropdown1">Dropdown 1</a></li>
              <li><a href="#dropdown2">Dropdown 2</a></li>
              <li><a href="#dropdown3">Dropdown 3</a></li>
            </ul>
          </li>
          <li><a href="#contact">Contact</a></li>
        </ul>

        <i
          class="mobile-nav-toggle d-xl-none"
          :class="isMobileNavActive ? 'bi-x' : 'bi-list'"
          @click="toggleMobileNav"
        ></i>
      </nav>

      <a class="btn-getstarted " href="#about">Get Started</a>
    </div>
  </header>
</template>

<script>
import { ref, watch, onMounted } from "vue";

export default {
  setup() {
    const isMobileNavActive = ref(false);

    const toggleMobileNav = () => {
      isMobileNavActive.value = !isMobileNavActive.value;
    };

    watch(isMobileNavActive, (val) => {
      if (val) {
        document.body.classList.add("mobile-nav-active");
      } else {
        document.body.classList.remove("mobile-nav-active");
      }
    });

    onMounted(() => {
      const navLinks = document.querySelectorAll(".navmenu a");

      // ScrollSpy
      const scrollSpy = () => {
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
      window.addEventListener("scroll", scrollSpy);
      window.addEventListener("load", scrollSpy);

      // Dropdown موبایل
      document.querySelectorAll(".navmenu .toggle-dropdown").forEach((arrow) => {
        arrow.addEventListener("click", (e) => {
          e.preventDefault();
          const parent = arrow.parentNode;
          const submenu = parent.nextElementSibling;
          parent.classList.toggle("active");
          submenu.classList.toggle("dropdown-active");
        });
      });

      // بستن منوی موبایل وقتی روی لینک کلیک شد
      navLinks.forEach((link) => {
        link.addEventListener("click", () => {
          if (isMobileNavActive.value) {
            isMobileNavActive.value = false; // منو بسته شود
          }
        });
      });
    });

    return {
      isMobileNavActive,
      toggleMobileNav,
    };
  },
};
</script>

<style scoped>
.navmenu {
  transition: transform 0.3s ease;
}

.navmenu.mobile-nav-active {
  transform: translateX(0) !important;
}
.mobile-nav-toggle {
  cursor: pointer;
  font-size: 1.5rem;
}
</style>
