<template>
  <section class="management-section">
    <!-- Columna del Formulario -->
    <div class="section-form-card">
      <h2 class="card-title">
        {{ enModoEdicion ? '📝 Editando Cliente' : '➕ Añadir Nuevo Cliente' }}
      </h2>
      <form @submit.prevent="manejarSubmit" class="form">
        <div class="form-group">
          <label for="nombre-cliente">Nombre (*)</label>
          <input id="nombre-cliente" v-model="formCliente.nombre" placeholder="Nombre completo del cliente" required />
        </div>
        <div class="form-group">
          <label for="correo-cliente">Correo Electrónico (*)</label>
          <input id="correo-cliente" v-model="formCliente.correo" placeholder="ejemplo@correo.com" type="email" required />
        </div>
        <div class="form-group">
          <label for="telefono-cliente">Teléfono</label>
          <input id="telefono-cliente" v-model="formCliente.telefono" placeholder="Número de teléfono" />
        </div>
        <div class="form-group">
          <label for="direccion-cliente">Dirección</label>
          <input id="direccion-cliente" v-model="formCliente.direccion" placeholder="Dirección del cliente" />
        </div>
        <div class="flex space-x-4">
          <button type="submit" class="submit-button flex-grow">
            {{ enModoEdicion ? 'Guardar Cambios' : 'Agregar Cliente' }}
          </button>
          <button v-if="enModoEdicion" @click="cancelarEdicion" type="button" class="cancel-button flex-grow">
            Cancelar
          </button>
        </div>
      </form>
    </div>

    <!-- Columna de la Tabla -->
    <div class="section-table-card">
      <h3 class="table-title">Clientes Registrados</h3>
      <div class="table-container">
        <table class="data-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Nombre</th>
              <th>Correo</th>
              <th>Teléfono</th>
              <th>Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="clientes.length === 0">
              <td colspan="5" class="empty-state">No hay clientes para mostrar.</td>
            </tr>
            <tr v-for="cliente in clientes" :key="cliente.id_cliente">
              <td class="font-medium">#{{ cliente.id_cliente }}</td>
              <td>{{ cliente.nombre }}</td>
              <td>{{ cliente.correo }}</td>
              <td>{{ cliente.telefono || 'N/A' }}</td>
              <td class="action-buttons">
                <button @click="iniciarEdicion(cliente)" class="text-blue-600 hover:text-blue-800">Editar</button>
                <button @click="eliminarCliente(cliente.id_cliente)" class="text-red-600 hover:text-red-800">Eliminar</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue';

// --- Definición de Tipos ---
interface Cliente {
  id_cliente: number;
  nombre: string;
  correo: string;
  telefono?: string | null;
  direccion?: string | null;
}

// --- Props (Datos que vienen del padre, App.vue) ---
const props = defineProps<{
  clientes: Cliente[];
  apiUrl: string;
}>();

// --- Emits (Eventos que se envían al padre) ---
const emit = defineEmits(['recargar-datos', 'mostrar-notificacion']);

// --- Estado Reactivo del Componente ---
const enModoEdicion = ref(false);
const formCliente = ref({
  id_cliente: null as number | null,
  nombre: '',
  correo: '',
  telefono: '',
  direccion: ''
});

// --- Funciones de Interacción ---
const limpiarFormulario = () => {
  enModoEdicion.value = false;
  formCliente.value = { id_cliente: null, nombre: '', correo: '', telefono: '', direccion: '' };
};

const iniciarEdicion = (cliente: Cliente) => {
  enModoEdicion.value = true;
  formCliente.value = {
    id_cliente: cliente.id_cliente,
    nombre: cliente.nombre,
    correo: cliente.correo,
    telefono: cliente.telefono || '',
    direccion: cliente.direccion || '',
  };
};

const cancelarEdicion = () => {
  limpiarFormulario();
};

const manejarSubmit = () => {
  if (enModoEdicion.value) {
    actualizarCliente();
  } else {
    agregarCliente();
  }
};

// --- Funciones de API (CRUD) ---
const agregarCliente = async () => {
  try {
    const response = await fetch(props.apiUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formCliente.value),
    });
    if (!response.ok) throw new Error('El servidor devolvió un error al crear.');
    
    limpiarFormulario();
    emit('mostrar-notificacion', '✅ Éxito', 'El cliente fue agregado correctamente.');
    emit('recargar-datos'); // Avisa al padre que recargue la lista
  } catch (error: any) {
    emit('mostrar-notificacion', '❌ Error', `No se pudo agregar el cliente. ${error.message}`, 'error');
  }
};

const actualizarCliente = async () => {
  if (!formCliente.value.id_cliente) return;
  try {
    const url = `${props.apiUrl}/${formCliente.value.id_cliente}`;
    const response = await fetch(url, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formCliente.value),
    });
    if (!response.ok) throw new Error('El servidor devolvió un error al actualizar.');
    
    limpiarFormulario();
    emit('mostrar-notificacion', '✅ Éxito', 'El cliente fue actualizado correctamente.');
    emit('recargar-datos');
  } catch (error: any) {
    emit('mostrar-notificacion', '❌ Error', `No se pudo actualizar el cliente. ${error.message}`, 'error');
  }
};

const eliminarCliente = async (id: number) => {
  if (!confirm('¿Estás seguro de que quieres eliminar este cliente? Esta acción no se puede deshacer.')) return;
  try {
    const url = `${props.apiUrl}/${id}`;
    const response = await fetch(url, { method: 'DELETE' });
    if (!response.ok) throw new Error('El servidor devolvió un error al eliminar.');
    
    emit('mostrar-notificacion', '✅ Éxito', 'El cliente fue eliminado correctamente.');
    emit('recargar-datos');
  } catch (error: any) {
    emit('mostrar-notificacion', '❌ Error', `No se pudo eliminar el cliente. ${error.message}`, 'error');
  }
};
</script>

<style scoped>
/* Estilos compartidos de App.vue */
.management-section {
  display: grid;
  grid-template-columns: 380px 1fr;
  gap: 2rem;
  align-items: flex-start;
}
.section-form-card, .section-table-card {
  background-color: var(--clr-foreground);
  border-radius: 0.75rem;
  box-shadow: var(--shadow);
  padding: 1.75rem;
}
.card-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
  color: var(--clr-text-primary);
  border-bottom: 1px solid var(--clr-border);
  padding-bottom: 1rem;
}
.form { display: flex; flex-direction: column; gap: 1rem; }
.form-group { display: flex; flex-direction: column; }
.form-group label { font-size: 0.875rem; font-weight: 500; color: var(--clr-text-secondary); margin-bottom: 0.5rem; }
.form-group input { padding: 0.75rem; border: 1px solid var(--clr-border); border-radius: 0.5rem; font-size: 1rem; transition: box-shadow 0.2s, border-color 0.2s; }
.form-group input:focus { outline: none; border-color: var(--clr-primary); box-shadow: 0 0 0 3px #c7d2fe; }
.submit-button, .cancel-button { display: flex; justify-content: center; align-items: center; gap: 0.5rem; color: white; padding: 0.75rem; border: none; border-radius: 0.5rem; font-size: 1rem; font-weight: 600; cursor: pointer; transition: background-color 0.2s, transform 0.1s; margin-top: 1rem; }
.submit-button { background-color: var(--clr-primary); }
.submit-button:hover { background-color: var(--clr-primary-hover); transform: translateY(-2px); }
.cancel-button { background-color: var(--clr-text-secondary); }
.cancel-button:hover { background-color: #4b5563; transform: translateY(-2px); }
.table-title { font-size: 1.125rem; font-weight: 600; margin-bottom: 1rem; color: var(--clr-text-primary); }
.table-container { overflow-x: auto; }
.data-table { width: 100%; border-collapse: collapse; text-align: left; }
.data-table th, .data-table td { padding: 1rem 1.25rem; border-bottom: 1px solid var(--clr-border); vertical-align: middle; }
.data-table th { font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.05em; color: var(--clr-text-secondary); background-color: #f9fafb; }
.data-table tr:last-child td { border-bottom: none; }
.data-table tr:hover { background-color: #f9fafb; }
.empty-state { text-align: center; color: var(--clr-text-secondary); padding: 2.5rem; font-style: italic; }
.action-buttons { display: flex; gap: 1rem; }
.action-buttons button { font-weight: 600; transition: color 0.2s; }
@media (max-width: 992px) { .management-section { grid-template-columns: 1fr; } }
</style>