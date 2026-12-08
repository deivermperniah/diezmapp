<script setup>
import PButton from 'primevue/button'
</script>

<template>
  <section class="not-found">
    <strong>404</strong>
    <h2>Página no encontrada</h2>
    <p>La página que buscas no existe o fue movida.</p>
    <RouterLink to="/">
      <PButton label="Ir al dashboard" icon="pi pi-home" />
    </RouterLink>
  </section>
</template>

<style scoped>
.not-found {
  display: grid;
  justify-items: center;
  gap: 8px;
  padding: 60px 20px;
  text-align: center;
}

strong {
  color: var(--color-primary);
  font-size: 64px;
  font-weight: 900;
  line-height: 1;
}

h2 {
  margin: 0;
  color: var(--color-ink);
  font-size: 20px;
  font-weight: 900;
}

p {
  margin: 0 0 12px;
  color: var(--color-muted);
}
</style>
