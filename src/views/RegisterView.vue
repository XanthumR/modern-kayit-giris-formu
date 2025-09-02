<script setup lang="ts">
import { computed, reactive } from 'vue'
import useVuelidate from '@vuelidate/core'
import { required, email, minLength, sameAs } from '@vuelidate/validators'
import { useRouter } from 'vue-router'

const router = useRouter()

const form = reactive({
  email: '',
  password: '',
  confirmPassword: ''
})

const rules = computed(() =>{
return {
  email: { required, email },
  password: { required, minLength: minLength(6) },
  confirmPassword: {
    required,
    sameAs: sameAs(form.password)
  }
}
})

const v$ = useVuelidate(rules, form)

const onSubmit = async () => {
  const result = await v$.value.$validate()
  if (result) {
    alert(`Kayıt başarılı: ${form.email}`)
    router.push('/login')
  }
}
</script>

<template>
  <v-container class="d-flex align-center justify-center fill-height" >
    <v-card class="pa-6" width="400" style="background: linear-gradient(45deg, #ff7e5f, #feb47b);">
      <v-card-title class="text-h6">Register</v-card-title>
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
          ></v-text-field>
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
          <v-text-field
            v-model="form.confirmPassword"
            label="Confirm Password"
            type="password"
            :error="v$.confirmPassword.$error"
            :error-messages="v$.confirmPassword.$errors.map(e => e.$message.toString())"
            required
            variant="outlined"
            clearable
            persistent-clear
          />
          <v-btn type="submit" color="success" block class="mt-4">
            Register{{ console.log(v$.confirmPassword.$error) }}
          </v-btn>
          <v-btn variant="text" block @click="router.push('/login')">
            Zaten hesabın var mı? Giriş yap
          </v-btn>
        </v-form>
      </v-card-text>
    </v-card>
  </v-container>
</template>


