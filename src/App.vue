<script setup>
import { ref } from 'vue'
import WelcomeCard from './components/WelcomeCard.vue'

const nombre = ref('Ángel')
</script>

<template>
  <div class="min-vh-100 d-flex flex-column">
    <nav class="navbar navbar-dark bg-primary shadow-sm">
      <div class="container">
        <span class="navbar-brand fw-semibold mb-0">Ejemplo1</span>
        <span class="navbar-text text-white-50 small">
          Hola, {{ nombre || 'Invitado' }}
        </span>
      </div>
    </nav>

    <main class="container my-auto py-5">
      <div class="row justify-content-center">
        <div class="col-lg-9">
          <WelcomeCard :nombre="nombre" />

          <div class="card border-0 shadow-sm rounded-4 mt-4">
            <div class="card-body p-4">
              <label for="nombreInput" class="form-label fw-semibold">
                Personalizar nombre mostrado
              </label>
              <div class="input-group">
                <input
                  id="nombreInput"
                  v-model="nombre"
                  type="text"
                  class="form-control"
                  placeholder="Escribe tu nombre"
                />
                <button
                  type="button"
                  class="btn btn-outline-secondary"
                  @click="nombre = 'Ángel'"
                >
                  Restablecer
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <footer class="py-3 text-center text-secondary small border-top bg-white">
      <div class="container">
        Aplicación creada para <strong>{{ nombre || 'Ángel' }}</strong> con Vue + Vite + Bootstrap
      </div>
    </footer>
  </div>
</template>
