<template>
  <div class="container">
    <Sidebar />

    <main class="main">
      <div class="dashboardHeader">
        <h1>Welcome back!</h1>
        <button class="logoutButton" @click="handleLogout">Logout</button>
      </div>

      <p>Here's a summary of your tickets.</p>

      <div class="stats">
        <div class="card">
          <h2>152</h2>
          <p>Total Tickets</p>
          <span class="growth">+5.2% from last week</span>
        </div>

        <div class="card">
          <h2>34</h2>
          <p>Open Tickets</p>
          <span class="growth">+1.8% from last week</span>
        </div>

        <div class="card">
          <h2>118</h2>
          <p>Resolved Tickets</p>
          <span class="growth">+8.1% from last week</span>
        </div>
      </div>

      <section class="tableSection">
        <h2>Recent Tickets</h2>
        <table class="ticketTable">
          <thead>
            <tr>
              <th>Ticket ID</th>
              <th>Subject</th>
              <th>Status</th>
              <th>Last Updated</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="ticket in tickets" :key="ticket.id">
              <td>{{ ticket.id }}</td>
              <td>{{ ticket.subject }}</td>
              <td>
                <span
                  :class="{
                    statusOpen: ticket.status === 'Open',
                    statusResolved: ticket.status === 'Resolved',
                  }"
                >
                  {{ ticket.status }}
                </span>
              </td>
              <td>{{ ticket.updated }}</td>
              <td>
                <button class="linkBtn">View Details</button>
              </td>
            </tr>
          </tbody>
        </table>
      </section>

      <Footer />
    </main>
  </div>
</template>

<script setup>
import Sidebar from "../Sidebar.vue";
import Footer from "../Footer.vue";
import { useRouter } from "vue-router";

const router = useRouter();

const tickets = [
  {
    id: "#8621",
    subject: "Login button not working on Safari",
    status: "Open",
    updated: "2 hours ago",
  },
  {
    id: "#8620",
    subject: "Cannot export data to CSV",
    status: "Resolved",
    updated: "5 hours ago",
  },
  {
    id: "#8619",
    subject: "API integration failing",
    status: "Resolved",
    updated: "1 day ago",
  },
  {
    id: "#8618",
    subject: "User profile picture upload error",
    status: "Open",
    updated: "1 day ago",
  },
];

function handleLogout() {
  localStorage.removeItem("ticketapp_session");
  router.push("/");
}
</script>

<style scoped>
.container {
  display: flex;
  min-height: 100vh;
  background: #fff;
  color: #333;
  font-family: Inter, sans-serif;
  max-width: 1440px;
  margin: 0 auto;
}

.main {
  flex: 1;
  padding: 45px 50px;
  overflow-x: hidden;
}

/* Adjust layout for small screens */
@media (max-width: 480px) {
  .container {
    flex-direction: column;
  }

  .main {
    padding: 20px 18px;
  }
}

@media (max-width: 360px) {
  .main {
    padding: 16px 14px;
  }
}

/* Dashboard Header */
.dashboardHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 12px;
}

.dashboardHeader h1 {
  font-size: 2rem;
  margin: 0;
}

.dashboardHeader + p {
  color: #666;
  font-size: 15px;
  margin-top: 0;
  margin-bottom: 25px;
}

/* Logout button */
.logoutButton {
  background-color: #40c156;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 10px 20px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  transition: all 0.2s ease;
}

.logoutButton:hover {
  background-color: #36a94b;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(64, 193, 86, 0.3);
}

/* Stats Cards */
.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  margin-top: 25px;
}

.card {
  background: #f7f7f7;
  padding: 28px 24px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.card h2 {
  font-size: 2.2rem;
  margin: 0 0 8px 0;
  color: #333;
}

.card p {
  margin: 0;
  color: #666;
  font-size: 15px;
}

.growth {
  display: block;
  margin-top: 10px;
  color: #40c156;
  font-size: 0.9rem;
  font-weight: 500;
}

/* Table Section */
.tableSection {
  margin-top: 50px;
  overflow-x: auto;
}

.tableSection h2 {
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.ticketTable {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.ticketTable th {
  background: #f9f9f9;
  font-weight: 600;
  color: #555;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.5px;
}

.ticketTable th,
.ticketTable td {
  padding: 16px 18px;
  border-bottom: 1px solid #eee;
  text-align: left;
}

.ticketTable tbody tr:hover {
  background: #fafafa;
}

.statusOpen {
  background: #ffe8cc;
  color: #ff9800;
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 500;
}

.statusResolved {
  background: #d4edda;
  color: #40c156;
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 500;
}

.linkBtn {
  color: #40c156;
  background: none;
  border: none;
  cursor: pointer;
  font-weight: 600;
  font-size: 14px;
  transition: color 0.2s ease;
}

.linkBtn:hover {
  color: #36a94b;
  text-decoration: underline;
}

/* Responsive Cards */
@media (max-width: 1024px) {
  .stats {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .stats {
    grid-template-columns: 1fr;
  }
}
</style>
