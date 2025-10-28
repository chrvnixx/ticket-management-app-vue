<script setup>
import { useRouter } from "vue-router";
import Header from "./Header.vue";
import Footer from "./Footer.vue";
import wavyBg from "../assets/wavy-background.svg";
import plusIcon from "../assets/icons8-plus-48.png";
import profileIcon from "../assets/icons8-profile-48.png";
import messageIcon from "../assets/icons8-message-48.png";
import pfp1 from "../assets/r-d-smith-S1z65AHntBo-unsplash.jpg";
import pfp2 from "../assets/brooke-cagle-V3twiVfbhz0-unsplash.jpg";
import pfp3 from "../assets/darshan-patel-QJEVpydulGs-unsplash.jpg";

const router = useRouter();

const navigateTo = (path) => {
  router.push(path);
};
</script>

<template>
  <main>
    <svg
      class="svgCircle"
      height="1000"
      width="200"
      xmlns="http://www.w3.org/2000/svg"
    >
      <circle r="80" cx="80" cy="80" fill="white" />
    </svg>
    <svg
      class="svgCircle"
      height="1000"
      width="1000"
      xmlns="http://www.w3.org/2000/svg"
    >
      <circle r="80" cx="400" cy="200" fill="white" />
    </svg>

    <Header />

    <div class="heroSection">
      <img class="wavyBg" :src="wavyBg" alt="wavy background" />

      <h1>
        Your One-stop Solution to Manage
        <span class="greenText"
          >Customer<br />
          Suppport</span
        >
      </h1>

      <p class="para1">
        Ventix is a simple, intuitive, and powerful ticket management system
        designed <br />
        to help you provide outstanding customer service.
      </p>

      <div class="mainButtons">
        <button @click="navigateTo('/signup')" class="mainGetButton">
          <strong>Get Started</strong>
        </button>
        <button @click="navigateTo('/login')" class="mainLoginButton">
          <strong>Login</strong>
        </button>
      </div>

      <div class="heroSubSection">
        <h2>Everything you need, nothing you don't.</h2>
        <p class="para2">
          Ventix is packed with features to help you streamline your support but
          we've <br />
          kept it simple and intuitive to use
        </p>
      </div>

      <div class="ftCardContainer">
        <div class="ftCard">
          <img :src="plusIcon" alt="" />
          <h5>Effortless Ticket Creation</h5>
          <p>
            Create tickets in seconds with our <br />simple and intuitive
            interface.
          </p>
        </div>

        <div class="ftCard">
          <img :src="profileIcon" alt="" />
          <h5>Update Your Tickets on The Go</h5>
          <p>Update tickets in realtime even after submission.</p>
        </div>

        <div class="ftCard">
          <img :src="messageIcon" alt="" />
          <h5>Easy Deletion</h5>
          <p>Unclog your workspace by removing resolved tickets.</p>
        </div>
      </div>
    </div>

    <div class="testimonies">
      <h2>Loved by teams worldwide</h2>
      <div class="testimonyCardContainer">
        <div class="testimonyCard">
          <div class="pfpContainer">
            <img class="pfp1" :src="pfp1" alt="" />
          </div>
          <h5>David Smith</h5>
          <p>
            "Ventix has become a game- <br />changer for our support team,
            <br />
            we're resolving faster than <br />
            ever before"
          </p>
        </div>

        <div class="testimonyCard">
          <div class="pfpContainer">
            <img class="pfp2" :src="pfp2" alt="" />
          </div>
          <h5>Sarah Johnson</h5>
          <p>
            "I love how easy it is to use ventix, <br />I was able to get my
            whole team up<br />
            and running in minutes"
          </p>
        </div>

        <div class="testimonyCard">
          <div class="pfpContainer">
            <img class="pfp3" :src="pfp3" alt="" />
          </div>
          <h5>Tom chan</h5>
          <p>
            "Ticket creation is so seamless <br />i never thought i would be
            this excited <br />about creating and managing tickets"
          </p>
        </div>
      </div>
    </div>

    <Footer />
  </main>
</template>

<style scoped>
main {
  max-width: 1440px;
  margin: 0 auto;
  position: relative;
  width: 100%;
  overflow: hidden;
}

.heroSection {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-top: 30px;
  position: relative;
  padding: 0 1rem;
}

.wavyBg {
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 100%;
  max-width: 1440px;
  transform: translateX(-50%);
  z-index: 0;
  opacity: 0.6;
}

.heroSection h1 {
  text-align: center;
  font-size: 1.6rem;
  line-height: 1.4;
  margin: 0 auto;
  max-width: 90%;
  color: black;
}

.greenText {
  color: #40c156;
}

.para1 {
  text-align: center;
  font-size: 0.9rem;
  margin-top: 10px;
  color: #333;
}

.mainButtons {
  display: flex;
  justify-content: center;
  margin-top: 20px;
  flex-wrap: wrap;
  gap: 10px;
}

.mainGetButton,
.mainLoginButton {
  border: none;
  border-radius: 12px;
  padding: 10px 24px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.mainGetButton {
  background-color: #40c156;
  color: white;
}

.mainGetButton:hover {
  background-color: #34a749;
}

.mainLoginButton {
  background-color: white;
  box-shadow: 2px 1px 7px rgba(0, 0, 0, 0.15);
  color: black;
}

.heroSubSection {
  margin-top: 80px;
  text-align: center;
}

.heroSubSection h2 {
  font-size: 1.3rem;
  color: black;
}

.para2 {
  font-size: 0.9rem;
  color: #555;
}

/* ===== FEATURES ===== */
.ftCardContainer {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
  margin-top: 40px;
  justify-items: center;
  z-index: 1;
}

.ftCard {
  color: black;
  box-shadow: 2px 1px 7px rgba(0, 0, 0, 0.2);
  border-radius: 15px;
  padding: 20px;
  max-width: 250px;
  text-align: center;
  background-color: white;
  transition: transform 0.3s ease;
}

.ftCard:hover {
  transform: translateY(-5px);
}

.ftCard img {
  width: 28px;
}

.ftCard h5 {
  margin-top: 10px;
  font-size: 1rem;
}

.ftCard p {
  font-size: 0.85rem;
  margin-top: 6px;
  color: #444;
}

/* ===== TESTIMONIALS ===== */
.testimonies {
  text-align: center;
  margin-top: 100px;
  padding: 0 1rem;
}

.testimonies h2 {
  margin-bottom: 40px;
  font-size: 1.4rem;
  color: black;
}

.testimonyCardContainer {
  display: grid;
  grid-template-columns: 1fr;
  gap: 25px;
  justify-items: center;
}

.testimonyCard {
  border-radius: 15px;
  box-shadow: 2px 1px 7px rgba(0, 0, 0, 0.2);
  padding: 20px;
  width: 100%;
  max-width: 260px;
  background-color: white;
}

.pfpContainer {
  display: flex;
  justify-content: center;
  width: 60px;
  height: 60px;
  border-radius: 100%;
  overflow: hidden;
  margin: 0 auto 10px;
}

.pfpContainer img {
  width: 100%;
  height: auto;
  object-fit: cover;
}

.testimonyCard h5 {
  margin-bottom: 10px;
  font-size: 1rem;
}

.testimonyCard p {
  font-size: 0.85rem;
  color: #555;
}

/* ===== DECORATIVE CIRCLES ===== */
.svgCircle {
  position: absolute;
  z-index: 0;
  left: 0;
  top: 400px;
  transform: translateX(-20%);
  opacity: 0.6;
  max-width: 100%;
  overflow: hidden;
}

/* ======= RESPONSIVE BREAKPOINTS ======= */

/* Tablet (min-width: 768px) */
@media (min-width: 768px) {
  .heroSection h1 {
    font-size: 2.2rem;
    max-width: 80%;
  }

  .ftCardContainer {
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
  }

  .testimonyCardContainer {
    grid-template-columns: repeat(2, 1fr);
  }

  .para1,
  .para2 {
    font-size: 1rem;
  }
}

/* Desktop (min-width: 1024px) */
@media (min-width: 1024px) {
  .heroSection h1 {
    font-size: 2.6rem;
  }

  .ftCardContainer {
    grid-template-columns: repeat(3, 1fr);
    gap: 40px;
  }

  .testimonyCardContainer {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
