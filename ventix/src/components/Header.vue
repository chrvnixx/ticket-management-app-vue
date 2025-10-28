<script setup>
import { useRouter } from "vue-router";
import logoIcon from "../assets/icons8-tickets-48.png";

const router = useRouter();

const navigateTo = (path) => {
  router.push(path);
};
</script>

<template>
  <header class="header">
    <div @click="navigateTo('/')" class="logo">
      <img :src="logoIcon" alt="Logo" />
      <p><strong>Ventix</strong></p>
    </div>
    <div class="features">
      <p>Features</p>
      <p>Pricing</p>
      <p>Contact</p>
    </div>
    <div>
      <button @click="navigateTo('/login')" class="loginButton">
        <strong>Login</strong>
      </button>
      <button @click="navigateTo('/signup')" class="getButton">
        <strong>Get Started</strong>
      </button>
    </div>
  </header>
</template>

<style scoped>
.header {
  margin: 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  background: #fff;
  border-bottom: 1px solid #eee;
}

.logo {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
}

.logo img {
  width: 30px;
  height: 30px;
}

.logo p {
  color: black;
}

.features {
  display: flex;
  justify-content: center;
  gap: 20px;
  font-size: 14px;
  color: rgb(83, 83, 83);
}

.loginButton {
  background-color: rgba(236, 236, 236, 0.404);
  border: none;
  border-radius: 15px;
  padding: 7px 12px;
  font-size: 13px;
  cursor: pointer;
  color: black;
}

.getButton {
  background-color: #40c156;
  border: none;
  border-radius: 15px;
  padding: 7px 12px;
  font-size: 13px;
  color: white;
  margin-left: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.getButton:hover {
  background-color: #36a94b;
}

/* ========== RESPONSIVE DESIGN ========== */

/* TABLET */
@media (max-width: 1024px) {
  .header {
    padding: 10px 20px;
  }

  .features {
    gap: 15px;
    font-size: 13px;
  }
}

/* MOBILE */
@media (max-width: 768px) {
  .header {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }

  .features {
    width: 100%;
    justify-content: space-around;
    font-size: 13px;
  }

  .loginButton,
  .getButton {
    padding: 6px 10px;
    font-size: 12px;
  }
}

/* SMALL MOBILE */
@media (max-width: 480px) {
  .header {
    padding: 8px 15px;
  }

  .features {
    display: none;
  }

  .logo img {
    width: 26px;
    height: 26px;
  }

  .loginButton,
  .getButton {
    font-size: 11px;
    padding: 5px 9px;
  }
}
</style>
