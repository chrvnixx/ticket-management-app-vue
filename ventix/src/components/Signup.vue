<template>
  <div>
    <Header />

    <div class="container">
      <h2 class="title">Create an Account</h2>

      <form @submit.prevent="handleSubmit" class="form">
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

        <input
          type="password"
          name="confirmPassword"
          placeholder="Confirm Password"
          v-model="formData.confirmPassword"
          class="input"
        />
        <p v-if="errors.confirmPassword" class="error">
          {{ errors.confirmPassword }}
        </p>

        <button type="submit" class="button">Sign Up</button>

        <p class="switchText">
          Already have an account?
          <span class="link" @click="goToLogin">Log In</span>
        </p>
      </form>
    </div>

    <Footer />
  </div>
</template>

<script setup>
import { reactive } from "vue";
import { useRouter } from "vue-router";
import { useToast } from "vue-toastification";
import Header from "./Header.vue";
import Footer from "./Footer.vue";

const router = useRouter();
const toast = useToast();

const formData = reactive({
  email: "",
  password: "",
  confirmPassword: "",
});

const errors = reactive({});

function validate() {
  const newErrors = {};
  if (!formData.email) newErrors.email = "Email is required";
  else if (!/\S+@\S+\.\S+/.test(formData.email))
    newErrors.email = "Invalid email format";

  if (!formData.password) newErrors.password = "Password is required";
  else if (formData.password.length < 6)
    newErrors.password = "Password must be at least 6 characters";

  if (formData.confirmPassword !== formData.password)
    newErrors.confirmPassword = "Passwords do not match";

  return newErrors;
}

function handleSubmit() {
  const validationErrors = validate();
  Object.assign(errors, validationErrors);

  if (Object.keys(validationErrors).length > 0) {
    toast.error("Please fix the highlighted errors.");
    return;
  }

  localStorage.setItem("user", JSON.stringify(formData));
  toast.success("Signup successful!");
  router.push("/login");
}

function goToLogin() {
  router.push("/login");
}
</script>

<style scoped>
/* Desktop (1440px default) */
.container {
  width: 100%;
  max-width: 420px;
  margin: 100px auto;
  text-align: center;
  padding: 40px 35px;
  box-shadow: 2px 1px 7px rgba(0, 0, 0, 0.15);
  border-radius: 15px;
  background-color: white;
}

.title {
  margin-bottom: 25px;
  color: #40c156;
  font-weight: 700;
  font-size: 1.75rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.input {
  padding: 12px 14px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 15px;
  transition: border-color 0.2s ease;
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
  padding: 12px;
  cursor: pointer;
  margin-top: 10px;
  font-size: 15px;
  font-weight: 600;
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
  padding-left: 2px;
}

.switchText {
  font-size: 14px;
  margin-top: 15px;
  color: black;
}

.link {
  color: #40c156;
  cursor: pointer;
  font-weight: bold;
}

.link:hover {
  text-decoration: underline;
}

/* ========== RESPONSIVE BREAKPOINTS ========== */

/* Large Desktop (1200px - 1440px) */
@media (min-width: 1200px) and (max-width: 1440px) {
  .container {
    max-width: 400px;
    margin: 90px auto;
    padding: 35px 30px;
  }

  .title {
    font-size: 1.65rem;
  }
}

/* Tablet Large (1024px - 1199px) */
@media (min-width: 1024px) and (max-width: 1199px) {
  .container {
    max-width: 380px;
    margin: 80px auto;
    padding: 30px 28px;
  }

  .title {
    font-size: 1.6rem;
    margin-bottom: 22px;
  }

  .input {
    padding: 11px 13px;
    font-size: 14px;
  }

  .button {
    padding: 11px;
    font-size: 14px;
  }

  .switchText {
    font-size: 13px;
  }
}

/* Tablet (768px - 1023px) */
@media (min-width: 768px) and (max-width: 1023px) {
  .container {
    max-width: 360px;
    margin: 70px auto 60px;
    padding: 28px 25px;
  }

  .title {
    font-size: 1.5rem;
    margin-bottom: 20px;
  }

  .input {
    padding: 10px 12px;
    font-size: 14px;
  }

  .button {
    padding: 10px;
    font-size: 14px;
  }

  .switchText {
    font-size: 13px;
    margin-top: 12px;
  }
}

/* Mobile Large (480px - 767px) */
@media (min-width: 480px) and (max-width: 767px) {
  .container {
    width: 90%;
    max-width: 340px;
    margin: 60px auto 50px;
    padding: 25px 22px;
  }

  .title {
    font-size: 1.4rem;
    margin-bottom: 18px;
  }

  .input {
    padding: 10px 12px;
    font-size: 13px;
  }

  .button {
    padding: 10px;
    font-size: 13px;
  }

  .switchText {
    font-size: 12px;
    margin-top: 12px;
  }

  .error {
    font-size: 11px;
  }
}

/* Mobile Small (320px - 479px) */
@media (max-width: 479px) {
  .container {
    width: 92%;
    margin: 50px auto 40px;
    padding: 22px 18px;
    border-radius: 12px;
  }

  .title {
    font-size: 1.3rem;
    margin-bottom: 16px;
  }

  .form {
    gap: 8px;
  }

  .input {
    padding: 9px 11px;
    font-size: 13px;
    border-radius: 8px;
  }

  .button {
    padding: 9px;
    font-size: 13px;
    border-radius: 8px;
    margin-top: 8px;
  }

  .switchText {
    font-size: 12px;
    margin-top: 10px;
  }

  .error {
    font-size: 11px;
  }
}

/* Extra Small Mobile (< 360px) */
@media (max-width: 359px) {
  .container {
    width: 94%;
    margin: 40px auto 35px;
    padding: 20px 16px;
  }

  .title {
    font-size: 1.2rem;
  }

  .input,
  .button {
    font-size: 12px;
  }
}
</style>
