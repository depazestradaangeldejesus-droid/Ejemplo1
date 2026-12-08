<script setup>
import { computed, ref } from 'vue'

const props = defineProps({
  nombre: {
    type: String,
    default: 'Ángel'
  }
})

const mostrarDetalles = ref(false)

const saludoPorHora = computed(() => {
  const hora = new Date().getHours()
  if (hora < 12) return 'Buenos días'
  if (hora < 19) return 'Buenas tardes'
  return 'Buenas noches'
})
</script>

<template>
  <div class="card border-0 shadow-lg rounded-4 overflow-hidden">
    <div class="card-header bg-primary bg-gradient text-white p-4 p-md-5 border-0">
      <div class="d-flex flex-wrap gap-2 mb-3">
        <span class="badge rounded-pill text-bg-light text-primary">Vue 3</span>
        <span class="badge rounded-pill text-bg-light text-primary">Vite</span>
        <span class="badge rounded-pill text-bg-light text-primary">Bootstrap 5</span>
      </div>
      <p class="text-uppercase small fw-semibold opacity-75 mb-1">
        {{ saludoPorHora }}
      </p>
      <h1 class="display-5 fw-bold mb-2">
        ¡Bienvenido, {{ nombre || 'Invitado' }}!
      </h1>
      <p class="lead mb-0 opacity-90">
        Tu aplicación web base con Vue, Vite y Bootstrap está lista para empezar.
      </p>
    </div>

    <div class="card-body p-4 p-md-5 bg-white">
      <div class="row g-3 mb-4">
        <div class="col-md-4">
          <div class="p-3 bg-light rounded-3 h-100 border">
            <h2 class="h6 fw-bold text-primary mb-1">Vue 3 (JS)</h2>
            <p class="small text-secondary mb-0">
              Componentes reactivos con <code>&lt;script setup&gt;</code> en JavaScript.
            </p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="p-3 bg-light rounded-3 h-100 border">
            <h2 class="h6 fw-bold text-primary mb-1">Vite</h2>
            <p class="small text-secondary mb-0">
              Servidor de desarrollo rápido y compilación optimizada para producción.
            </p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="p-3 bg-light rounded-3 h-100 border">
            <h2 class="h6 fw-bold text-primary mb-1">Bootstrap 5</h2>
            <p class="small text-secondary mb-0">
              Sistema de rejilla responsivo y componentes CSS listos para usar.
            </p>
          </div>
        </div>
      </div>

      <button
        type="button"
        class="btn btn-outline-primary"
        @click="mostrarDetalles = !mostrarDetalles"
      >
        {{ mostrarDetalles ? 'Ocultar detalles' : 'Ver información del proyecto' }}
      </button>

      <div v-if="mostrarDetalles" class="alert alert-info mt-3 mb-0" role="alert">
        Proyecto creado en la carpeta <strong>Ejemplo1</strong>. Puedes editar
        <code>src/App.vue</code> y <code>src/components/WelcomeCard.vue</code> para personalizarlo.
      </div>
    </div>
  </div>
</template>
