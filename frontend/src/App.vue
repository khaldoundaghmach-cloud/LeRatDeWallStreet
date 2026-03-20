<script setup>
import { onMounted } from "vue";
import socket from "./services/socket";

onMounted(() => {
  socket.on("connect", () => {
    console.log("Connecté :", socket.id);
  });
});
</script>

<template>
  <h1>Vue connecté au serveur</h1>
</template>