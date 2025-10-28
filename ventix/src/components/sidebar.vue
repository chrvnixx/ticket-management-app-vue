<template>
  <aside class="sidebar">
    <div @click="goHome" class="logoContainer">
      <img class="logoIcon" :src="logoIcon" alt="Logo" />
      <p class="logoText"><strong>Ventix</strong></p>
    </div>

    <nav class="nav">
      <RouterLink
        to="/dashboard"
        :class="['navLink', { active: isActive('/dashboard') }]"
      >
        Dashboard
      </RouterLink>

      <RouterLink
        to="/tickets"
        :class="['navLink', { active: isActive('/tickets') }]"
      >
        Ticket Management
      </RouterLink>
    </nav>

    <div class="profile">
      <img
        src="https://i.pravatar.cc/80?img=68"
        alt="User avatar"
        class="avatar"
      />
      <p>Taylor Smith</p>
      <span>taylor.smith@example.com</span>
      <button @click="logout" class="logoutBtn">Logout</button>
    </div>
  </aside>
</template>

<script setup>
import { useRouter, useRoute, RouterLink } from "vue-router";
import logoIcon from "../assets/icons8-tickets-48.png";

const router = useRouter();
const route = useRoute();

const goHome = () => router.push("/");
const logout = () => router.push("/login");
const isActive = (path) => route.path === path;
</script>

<style scoped>
.sidebar {
  width: 260px;
  background: #f9f9f9;
  border-right: 1px solid #ddd;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 24px 20px;
  transition: all 0.3s ease;
  min-height: 100vh;
  font-family: Inter, sans-serif;
  color: #333;
  position: relative;
  z-index: 2;
}

/* Logo section */
.logoContainer {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  transition: transform 0.2s ease;
}

.logoContainer:hover {
  transform: scale(1.02);
}

.logoIcon {
  width: 40px;
  height: 40px;
}

.logoText {
  color: black;
  font-size: 1.4rem;
  font-weight: bold;
  margin: 0;
}

/* Navigation links */
.nav {
  margin-top: 35px;
  display: flex;
  flex-direction: column;
}

.navLink {
  padding: 12px 16px;
  margin-bottom: 10px;
  color: #333;
  text-decoration: none;
  border-radius: 8px;
  transition: all 0.3s ease;
  font-size: 15px;
  font-weight: 500;
}

.navLink:hover {
  background: #e8f5ea;
  color: #40c156;
}

.navLink.active {
  background: #40c156;
  color: white;
}

/* Profile section */
.profile {
  text-align: center;
  font-size: 0.9rem;
  padding-top: 20px;
  border-top: 1px solid #e0e0e0;
}

.profile p {
  margin: 8px 0 4px 0;
  font-weight: 600;
  font-size: 15px;
}

.profile span {
  color: #666;
  font-size: 13px;
  display: block;
  margin-bottom: 12px;
}

.avatar {
  border-radius: 50%;
  width: 64px;
  height: 64px;
  margin-bottom: 12px;
  border: 2px solid #e0e0e0;
  transition: transform 0.2s ease;
}

.avatar:hover {
  transform: scale(1.05);
  border-color: #40c156;
}

.logoutBtn {
  border: none;
  background: transparent;
  color: #40c156;
  cursor: pointer;
  font-weight: 600;
  font-size: 14px;
  padding: 6px 12px;
  transition: all 0.2s ease;
}

.logoutBtn:hover {
  background: #e8f5ea;
  border-radius: 6px;
}

/* Responsive fix for 360px and below */
@media (max-width: 480px) {
  .sidebar {
    width: 100%;
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    border-right: none;
    border-bottom: 1px solid #ddd;
    padding: 10px 16px;
    min-height: auto;
  }

  .logoContainer {
    justify-content: flex-start;
    gap: 8px;
  }

  .logoIcon {
    width: 28px;
    height: 28px;
  }

  .logoText {
    font-size: 1.1rem;
  }

  .nav {
    flex-direction: row;
    gap: 10px;
    margin-top: 0;
  }

  .navLink {
    padding: 6px 10px;
    font-size: 13px;
    margin-bottom: 0;
  }

  .profile {
    display: none;
  }
}

@media (max-width: 360px) {
  .sidebar {
    padding: 8px 12px;
  }

  .logoText {
    font-size: 1rem;
  }

  .navLink {
    padding: 5px 8px;
    font-size: 12px;
  }
}
</style>
