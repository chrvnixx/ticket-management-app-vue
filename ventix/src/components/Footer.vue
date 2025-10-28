<script setup>
import logoIcon from "../assets/icons8-tickets-48.png";
import twitterIcon from "../assets/icons8-twitter-50.png";
import linkedinIcon from "../assets/icons8-linkedin-50.png";
import facebookIcon from "../assets/icons8-facebook-50.png";
</script>

<template>
  <footer class="footer">
    <div class="logo">
      <img :src="logoIcon" alt="Logo" />
      <p><strong>Ventix</strong></p>
    </div>
    <div class="privacyTerms">
      <p>Privacy Policy</p>
      <p>Terms of Service</p>
    </div>
    <div class="socialIconsContainer">
      <img class="socialIcons" :src="twitterIcon" alt="twitter logo" />
      <img class="socialIcons" :src="linkedinIcon" alt="linkedin logo" />
      <img class="socialIcons" :src="facebookIcon" alt="facebook logo" />
    </div>
    <p class="rights">2023 Ventix All rights reserved</p>
  </footer>
</template>

<style scoped>
.footer {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  margin-top: 60px;
  padding: 20px;
  background-color: #fafafa;
  border-top: 1px solid #eee;
}

.logo {
  display: flex;
  align-items: center;
  gap: 5px;
}

.logo p {
  color: black;
}

.logo img {
  width: 30px;
  height: 30px;
}

.privacyTerms {
  display: flex;
  justify-content: center;
  gap: 15px;
  font-size: 13px;
  margin-top: 10px;
  color: #555;
}

.socialIconsContainer {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-top: 10px;
}

.socialIcons {
  width: 20px;
  height: 20px;
  cursor: pointer;
  transition: transform 0.2s;
}

.socialIcons:hover {
  transform: scale(1.1);
}

.rights {
  font-size: 12px;
  margin-top: 10px;
  color: #777;
}

/* ========== RESPONSIVE DESIGN ========== */

/* TABLET */
@media (max-width: 1024px) {
  .footer {
    margin-top: 40px;
    padding: 15px;
  }
}

/* MOBILE */
@media (max-width: 768px) {
  .footer {
    margin-top: 30px;
    padding: 15px;
  }

  .privacyTerms {
    font-size: 12px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .socialIconsContainer {
    gap: 8px;
  }
}

/* SMALL MOBILE */
@media (max-width: 480px) {
  .logo img {
    width: 24px;
    height: 24px;
  }

  .privacyTerms {
    flex-direction: column;
    gap: 5px;
  }

  .rights {
    font-size: 11px;
  }
}
</style>
