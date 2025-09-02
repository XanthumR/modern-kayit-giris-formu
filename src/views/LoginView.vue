<script setup lang="ts">
import { reactive } from 'vue'
import useVuelidate from '@vuelidate/core'
import { required, email, minLength } from '@vuelidate/validators'
import { useRouter } from 'vue-router'


const router = useRouter()

// Form state
const form = reactive({
  email: '',
  password: ''
})

// Kurallar
const rules = {
  email: { required, email },
  password: { required, minLength: minLength(6) }
}

const v$ = useVuelidate(rules, form)

const onSubmit = () => {
  v$.value.$touch()
  if (!v$.value.$invalid) {
    alert(`Login başarılı: ${form.email}`)
  }
}
</script>

<template>
  <v-container class="d-flex align-center justify-center fill-height">
    <v-card class="pa-6" width="400" style="background: linear-gradient(45deg, #ff7e5f, #feb47b);">
      <v-card-title class="text-h6">Login</v-card-title>
      <v-card-text>
        <v-form @submit.prevent="onSubmit">

          <v-text-field
            v-model="form.email"
            label="Email"
            type="email"
            :error="v$.email.$error"
            :error-messages="v$.email.$errors.map(e => e.$message.toString())"
            required
            variant="outlined"
            clearable
            persistent-clear
          />
          <v-text-field
            v-model="form.password"
            label="Password"
            type="password"
            :error="v$.password.$error"
            :error-messages="v$.password.$errors.map(e => e.$message.toString())"
            required
            variant="outlined"
            clearable
            persistent-clear
          />
          <v-btn type="submit" color="primary" block class="mt-4">
            Login
          </v-btn>
          <v-btn variant="text" block @click="router.push('/register')">
            Hesabın yok mu? Kayıt ol
          </v-btn>
        </v-form>
      </v-card-text>
    </v-card>
  </v-container>
</template>
