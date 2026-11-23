<template>
  <q-page class="q-pa-md">
    <h1 class="text-h5">Detalji opažanja</h1>
    <p>Ovdje će biti prikaz pojedinog opažanja.</p>
    <p>Stranica „Detalji opažanja“ služi za prikaz svih prikupljenih podataka o jednoj zabilježenoj vrsti ili pojavi, uključujući fotografije, točnu lokaciju i vrijeme nalaza.</p>
    <p>Pored osnovnog pregleda, ova stranica omogućava korisnicima i stručnjacima da ostavljaju komentare, predlažu ili potvrđuju točnu identifikaciju i prate status provjere tog unosa.</p>
    <p>ID opažanja: {{ route.params.id }}</p>
  </q-page>
</template>


<script setup>
import { useRoute } from 'vue-router';
const route = useRoute();
</script>

