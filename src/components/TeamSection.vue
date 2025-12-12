<template>
   <!-- Team Section -->
    <section id="team" class="team section">
      <!-- Section Title -->
      <div class="container section-title" data-aos="fade-up">
        <h2>Team</h2>
        <p>Necessitatibus eius consequatur ex aliquid fuga eum quidem sint consectetur velit</p>
      </div><!-- End Section Title -->

      <div class="container" data-aos="fade-up" data-aos-delay="100">

        <div class="row">
          <div class="col-lg-4 team-intro" data-aos="fade-right" data-aos-delay="200">
            <div class="team-intro-content">
              <h2>Meet Our Experts</h2>
              <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin vestibulum dui sed justo finibus, in gravida felis iaculis. Suspendisse potenti.</p>
              <div class="team-navigation">
                <button class="team-nav-prev"><i class="bi bi-arrow-left"></i></button>
                <button class="team-nav-next"><i class="bi bi-arrow-right"></i></button>
              </div>
            </div>
          </div>

          <div class="col-lg-8 team-carousel-wrap">
            <div class="team-carousel swiper init-swiper">
           
              <div class="swiper-wrapper">

                <div class="swiper-slide">
                  <div class="member-card">
                    <div class="member-image">
                      <img src="@/assets/img/person/person-m-3.webp" class="img-fluid" alt="" loading="lazy">
                    </div>
                    <div class="member-info">
                      <h3>Marcus Wilson</h3>
                      <span>Chief Technology Officer</span>
                      <div class="member-social">
                        <a href="#"><i class="bi bi-twitter-x"></i></a>
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-linkedin"></i></a>
                      </div>
                      <div class="member-bio">
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut elit tellus, luctus nec ullamcorper mattis.</p>
                      </div>
                    </div>
                  </div>
                </div><!-- End slide item -->

                <div class="swiper-slide">
                  <div class="member-card">
                    <div class="member-image">
                      <img src="@/assets/img/person/person-f-5.webp" class="img-fluid" alt="" loading="lazy">
                    </div>
                    <div class="member-info">
                      <h3>Sophia Reynolds</h3>
                      <span>Product Designer</span>
                      <div class="member-social">
                        <a href="#"><i class="bi bi-twitter-x"></i></a>
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-linkedin"></i></a>
                      </div>
                      <div class="member-bio">
                        <p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.</p>
                      </div>
                    </div>
                  </div>
                </div><!-- End slide item -->

                <div class="swiper-slide">
                  <div class="member-card">
                    <div class="member-image">
                      <img src="@/assets/img/person/person-m-8.webp" class="img-fluid" alt="" loading="lazy">
                    </div>
                    <div class="member-info">
                      <h3>Daniel Chen</h3>
                      <span>Marketing Specialist</span>
                      <div class="member-social">
                        <a href="#"><i class="bi bi-twitter-x"></i></a>
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-linkedin"></i></a>
                      </div>
                      <div class="member-bio">
                        <p>Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
                      </div>
                    </div>
                  </div>
                </div><!-- End slide item -->

                <div class="swiper-slide">
                  <div class="member-card">
                    <div class="member-image">
                      <img src="@/assets/img/person/person-f-9.webp" class="img-fluid" alt="" loading="lazy">
                    </div>
                    <div class="member-info">
                      <h3>Olivia Thompson</h3>
                      <span>Lead Developer</span>
                      <div class="member-social">
                        <a href="#"><i class="bi bi-twitter-x"></i></a>
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-linkedin"></i></a>
                      </div>
                      <div class="member-bio">
                        <p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium.</p>
                      </div>
                    </div>
                  </div>
                </div><!-- End slide item -->

                <div class="swiper-slide">
                  <div class="member-card">
                    <div class="member-image">
                      <img src="@/assets/img/person/person-m-12.webp" class="img-fluid" alt="" loading="lazy">
                    </div>
                    <div class="member-info">
                      <h3>Jason Parker</h3>
                      <span>UI/UX Designer</span>
                      <div class="member-social">
                        <a href="#"><i class="bi bi-twitter-x"></i></a>
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-linkedin"></i></a>
                      </div>
                      <div class="member-bio">
                        <p>Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni.</p>
                      </div>
                    </div>
                  </div>
                </div><!-- End slide item -->

              </div>
            </div>
          </div>
        </div>

      </div>
    </section>
</template>

<script>
/* global Swiper */  
export default {
  name: "TeamSection",

  mounted() {
    if (window.Swiper) {
      new Swiper(".team-carousel", {
        loop: true,
        speed: 800,
        autoplay: { delay: 5000 },
        slidesPerView: 1,
        spaceBetween: 20,
        navigation: {
          nextEl: ".team-nav-next",
          prevEl: ".team-nav-prev",
        },
        breakpoints: {
          576: { slidesPerView: 2, spaceBetween: 20 },
          992: { slidesPerView: 2, spaceBetween: 30 },
        },
      });
    }
  }
};
</script>

<style scoped>
</style>
