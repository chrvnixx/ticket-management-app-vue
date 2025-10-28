<template>
  <div class="wrapper">
    <Header />

    <h2>Ticket Management</h2>
    <div class="layout">
      <!-- Create / Edit Form -->
      <div class="createSection">
        <h3>{{ editIndex !== null ? "Edit Ticket" : "Create New Ticket" }}</h3>

        <form @submit.prevent="handleSubmit" class="form">
          <label>Ticket Title</label>
          <input
            type="text"
            v-model="title"
            placeholder="e.g. Website login issue"
          />

          <label>Description</label>
          <textarea
            v-model="description"
            placeholder="Provide a detailed description..."
          ></textarea>

          <label>Priority</label>
          <select v-model="priority">
            <option>Low</option>
            <option>Medium</option>
            <option>High</option>
          </select>

          <button type="submit">
            {{ editIndex !== null ? "Update Ticket" : "Submit Ticket" }}
          </button>
        </form>
      </div>

      <!-- Ticket List -->
      <div class="ticketSection">
        <div class="topBar">
          <input
            type="text"
            placeholder="Search by title..."
            v-model="search"
          />
          <div class="filters">
            <button
              v-for="filter in ['All', 'Open', 'In Progress', 'Closed']"
              :key="filter"
              :class="{ active: statusFilter === filter }"
              @click="statusFilter = filter"
            >
              {{ filter }}
            </button>
          </div>
        </div>

        <div v-if="filteredTickets.length">
          <div
            v-for="(ticket, index) in filteredTickets"
            :key="ticket.id"
            class="ticketCard"
          >
            <div class="ticketHeader">
              <span
                class="status"
                :class="ticket.status.replace(/\s+/g, '').toLowerCase()"
              >
                {{ ticket.status }}
              </span>
              <span class="priority">Priority: {{ ticket.priority }}</span>
            </div>

            <h4>{{ ticket.title }}</h4>
            <p>{{ ticket.description }}</p>
            <small>Created: {{ ticket.createdAt }}</small>

            <div class="cardActions">
              <div class="statusButtons">
                <button @click="handleStatusChange(ticket.id, 'Open')">
                  Open
                </button>
                <button @click="handleStatusChange(ticket.id, 'In Progress')">
                  In Progress
                </button>
                <button @click="handleStatusChange(ticket.id, 'Closed')">
                  Closed
                </button>
              </div>

              <div class="editDelete">
                <button @click="handleEdit(index)">✏️</button>
                <button @click="handleDelete(ticket.id)">🗑️</button>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="noTickets">
          <p>No tickets found</p>
          <small>Create a new ticket to get started!</small>
        </div>
      </div>
    </div>

    <Footer />
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";
import Header from "../Header.vue";
import Footer from "../Footer.vue";
import { useToast } from "vue-toastification";

const toast = useToast();

const tickets = ref([]);
const title = ref("");
const description = ref("");
const priority = ref("Low");
const statusFilter = ref("All");
const search = ref("");
const editIndex = ref(null);

onMounted(() => {
  const stored = JSON.parse(localStorage.getItem("tickets")) || [];
  tickets.value = stored;
});

watch(
  tickets,
  (newTickets) => {
    localStorage.setItem("tickets", JSON.stringify(newTickets));
  },
  { deep: true }
);

function handleSubmit() {
  if (!title.value.trim() || !description.value.trim()) {
    toast("Please fill all fields");
    return;
  }

  const newTicket = {
    id: Date.now(),
    title: title.value,
    description: description.value,
    priority: priority.value,
    status: "Open",
    createdAt: new Date().toLocaleDateString(),
  };

  if (editIndex.value !== null) {
    const updated = [...tickets.value];
    updated[editIndex.value] = {
      ...updated[editIndex.value],
      title: title.value,
      description: description.value,
      priority: priority.value,
    };
    tickets.value = updated;
    editIndex.value = null;
  } else {
    tickets.value.push(newTicket);
  }

  title.value = "";
  description.value = "";
  priority.value = "Low";
}

function handleDelete(id) {
  if (confirm("Are you sure you want to delete this ticket?")) {
    tickets.value = tickets.value.filter((t) => t.id !== id);
  }
}

function handleEdit(index) {
  const t = tickets.value[index];
  title.value = t.title;
  description.value = t.description;
  priority.value = t.priority;
  editIndex.value = index;
}

function handleStatusChange(id, newStatus) {
  tickets.value = tickets.value.map((t) =>
    t.id === id ? { ...t, status: newStatus } : t
  );
}

const filteredTickets = computed(() =>
  tickets.value.filter((t) => {
    const matchesFilter =
      statusFilter.value === "All" || t.status === statusFilter.value;
    const matchesSearch = t.title
      .toLowerCase()
      .includes(search.value.toLowerCase());
    return matchesFilter && matchesSearch;
  })
);
</script>

<style scoped>
.wrapper {
  padding: 2rem;
  background: #f7f9fb;
  min-height: 100vh;
  color: #333;
}

.layout {
  display: flex;
  gap: 2rem;
  align-items: flex-start;
}

.createSection {
  flex: 0.35;
  background: white;
  padding: 1.5rem;
  border-radius: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form input,
.form textarea,
.form select {
  width: 100%;
  padding: 10px;
  border: 1px solid #dcdcdc;
  border-radius: 10px;
  font-size: 14px;
}

.form button {
  background: #40c156;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 12px;
  cursor: pointer;
  transition: 0.3s;
}

.form button:hover {
  background: #36a748;
}

.ticketSection {
  flex: 0.65;
}

.topBar {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.topBar input {
  flex: 1;
  margin-right: 1rem;
  padding: 10px;
  border: 1px solid #dcdcdc;
  border-radius: 10px;
}

.filters button {
  margin-right: 8px;
  background: none;
  border: 1px solid #ccc;
  padding: 8px 14px;
  border-radius: 8px;
  cursor: pointer;
}

.filters .active {
  background: #40c156;
  color: white;
  border: none;
}

.ticketCard {
  background: white;
  padding: 1.2rem;
  border-radius: 16px;
  margin-bottom: 1rem;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.ticketHeader {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.status {
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  color: white;
}

.status.open {
  background: #ffb84d;
}

.status.inprogress {
  background: #4096ff;
}

.status.closed {
  background: #40c156;
}

.cardActions {
  display: flex;
  justify-content: space-between;
  margin-top: 0.8rem;
}

.statusButtons button {
  background: #f5f5f5;
  border: 1px solid #ddd;
  padding: 5px 10px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 12px;
}

.statusButtons button:hover {
  background: #40c156;
  color: white;
}

.editDelete button {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
}

.noTickets {
  text-align: center;
  padding: 3rem;
  border: 2px dashed #ccc;
  border-radius: 16px;
  margin-top: 2rem;
}
</style>
