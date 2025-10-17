<template>
  <div class="app-container">
    <header class="app-header">
      <h1 class="app-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
        <span>Panel de Gestión de Clientes</span>
      </h1>
    </header>
    
    <main class="main-content">
      <ClienteList 
        :clientes="clientes" 
        :api-url="API_URL"
        @recargar-datos="cargarClientes"
        @mostrar-notificacion="mostrarNotificacion"
      />
    </main>

    <!-- Modal Global para Notificaciones -->
    <div v-if="showModal" class="modal-overlay" @click="showModal = false">
      <div class="modal-content" @click.stop>
        <h3 class="modal-title" :class="modalVariant === 'success' ? 'text-green-600' : 'text-red-600'">
          {{ modalTitle }}
        </h3>
        <p class="modal-message">{{ modalMessage }}</p>
        <button @click="showModal = false" class="modal-button" :class="modalVariant === 'success' ? 'bg-blue-500 hover:bg-blue-600' : 'bg-red-500 hover:bg-red-600'">
          Entendido
        </button>
      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import ClienteList from './components/ClienteList.vue';

// --- Definición de Tipos (el "contrato" de datos) ---
interface Cliente {
  id_cliente: number;
  nombre: string;
  correo: string;
  telefono?: string | null;
  direccion?: string | null;
}

// --- Configuración de la API ---
const API_URL = 'http://localhost:4000/api/clientes';

// --- Estado Reactivo Principal ---
const clientes = ref<Cliente[]>([]);
const showModal = ref(false);
const modalTitle = ref('');
const modalMessage = ref('');
const modalVariant = ref('success');

// --- Funciones ---
const mostrarNotificacion = (title: string, message: string, variant = 'success') => {
  modalTitle.value = title;
  modalMessage.value = message;
  modalVariant.value = variant;
  showModal.value = true;
};

const cargarClientes = async () => {
  try {
    const response = await fetch(API_URL);
    if (!response.ok) {
      throw new Error(`Error del servidor: ${response.status}`);
    }
    clientes.value = await response.json() as Cliente[];
  } catch (error: any) {
    console.error('Error al cargar clientes:', error);
    mostrarNotificacion('❌ Error de Conexión', `No se pudo conectar con el backend. Asegúrate de que esté corriendo en http://localhost:4000. Detalle: ${error.message}`, 'error');
  }
};

// Carga los datos iniciales cuando el componente se monta por primera vez
onMounted(cargarClientes);
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

:root {
  --clr-background: #f3f4f6;
  --clr-foreground: #ffffff;
  --clr-primary: #3b82f6;
  --clr-primary-hover: #2563eb;
  --clr-text-primary: #111827;
  --clr-text-secondary: #6b7280;
  --clr-border: #e5e7eb;
  --shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
}

body {
  font-family: 'Inter', sans-serif;
  background-color: var(--clr-background);
  color: var(--clr-text-primary);
}

.app-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.app-header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.app-title {
  font-size: 2.25rem;
  font-weight: 800;
  color: var(--clr-text-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}

/* Estilos del Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
}
.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 0.5rem;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  max-width: 24rem;
  width: 100%;
  text-align: center;
}
.modal-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 1rem;
}
.modal-message {
  color: var(--clr-text-secondary);
  margin-bottom: 1.5rem;
}
.modal-button {
  width: 100%;
  color: white;
  padding: 0.75rem;
  border-radius: 0.5rem;
}
</style>