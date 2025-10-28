<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useToast } from "vue-toastification";
import Header from "./Header.vue";
import Footer from "./Footer.vue";

const router = useRouter();
const toast = useToast();

const formData = ref({
  email: "",
  password: "",
});

const errors = ref({});

const validate = () => {
  const newErrors = {};
  if (!formData.value.email) newErrors.email = "Email is required";
  if (!formData.value.password) newErrors.password = "Password is required";
  return newErrors;
};

const handleSubmit = (e) => {
  e.preventDefault();
  const validationErrors = validate();
  if (Object.keys(validationErrors).length > 0) {
    errors.value = validationErrors;
    toast.error("Please fix the highlighted errors.");
    return;
  }

  const savedUser = JSON.parse(localStorage.getItem("user"));
  if (
    savedUser &&
    savedUser.email === formData.value.email &&
    savedUser.password === formData.value.password
  ) {
    localStorage.setItem("isAuthenticated", true);
    toast.success("Login successful!");
    router.push("/dashboard");
  } else {
    errors.value = { general: "Invalid email or password" };
    toast.error("Invalid email or password");
  }
};
</script>

<template>
  <div>
    <Header />
    <div class="container">
      <h2 class="title">Welcome Back</h2>

      <form @submit="handleSubmit" class="form">
        <input
          type="email"
          name="email"
          placeholder="Email"
          v-model="formData.email"
          class="input"
        />
        <p v-if="errors.email" class="error">{{ errors.email }}</p>

        <input
          type="password"
          name="password"
          placeholder="Password"
          v-model="formData.password"
          class="input"
        />
        <p v-if="errors.password" class="error">{{ errors.password }}</p>
        <p v-if="errors.general" class="error">{{ errors.general }}</p>

        <button type="submit" class="button">Login</button>

        <p class="switchText">
          Don’t have an account?
          <span class="link" @click="router.push('/signup')">Sign Up</span>
        </p>
      </form>
    </div>
    <Footer />
  </div>
</template>

<style scoped>
.container {
  width: 100%;
  max-width: 400px;
  margin: 100px auto;
  text-align: center;
  padding: 30px;
  box-shadow: 2px 1px 7px rgba(0, 0, 0, 0.15);
  border-radius: 15px;
  background-color: white;
}

.title {
  margin-bottom: 20px;
  color: #40c156;
  font-weight: 700;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.input {
  padding: 10px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 14px;
}

.input:focus {
  border-color: #40c156;
  outline: none;
}

.button {
  background-color: #40c156;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 10px;
  cursor: pointer;
  margin-top: 10px;
  transition: all 0.2s ease;
}

.button:hover {
  background-color: #36a94b;
}

.error {
  color: red;
  font-size: 12px;
  margin: 0;
  text-align: left;
}

.switchText {
  font-size: 13px;
  margin-top: 10px;
  color: black;
}

.link {
  color: #40c156;
  cursor: pointer;
  font-weight: bold;
}

/* Responsive */
@media (max-width: 1024px) {
  .container {
    margin: 80px auto;
    padding: 25px;
  }
}

@media (max-width: 768px) {
  .container {
    width: 90%;
    margin: 60px auto;
    padding: 20px;
  }

  .title {
    font-size: 1.5rem;
  }

  .input {
    font-size: 13px;
    padding: 9px;
  }

  .button {
    font-size: 14px;
    padding: 9px;
  }

  .switchText {
    font-size: 12px;
  }
}

@media (max-width: 480px) {
  .container {
    margin: 40px auto;
    padding: 18px;
    border-radius: 10px;
  }

  .title {
    font-size: 1.3rem;
  }

  .input {
    font-size: 12px;
  }

  .button {
    padding: 8px;
  }
}
</style>
