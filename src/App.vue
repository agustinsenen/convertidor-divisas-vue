<template>
    <div :class="themeClass" class="app-container">

        <!-- Barra superior -->
        <header class="top-bar">
            <h1>Proyecto para Convertir Divisas</h1>

            <button class="theme-toggle" @click="toggleTheme">
                <span v-if="isDark">🌙 Modo Oscuro</span>
                <span v-else>☀️ Modo Claro</span>
            </button>
        </header>

        <!-- Contenido principal -->
        <main>
            <CurrencyConverter />
        </main>

    </div>
</template>

<script setup>
    import { ref, computed, onMounted } from "vue";
    import CurrencyConverter from "./components/CurrencyConverter.vue";

    // Modo guardado en localStorage - Para llevar un historial de lo que vamos convirtiendo
    const isDark = ref(false);

    onMounted(() => {
        const storedTheme = localStorage.getItem("theme");
        isDark.value = storedTheme === "dark";
    });

    const toggleTheme = () => {
        isDark.value = !isDark.value;
        localStorage.setItem("theme", isDark.value ? "dark" : "light");
    };

    const themeClass = computed(() => (isDark.value ? "dark-mode" : "light-mode"));
</script>

<style>
    .app-container {
        min-height: 100vh;
        padding-bottom: 40px;
    }

    .top-bar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 20px 30px;
        font-size: 1.3rem;
    }

    .theme-toggle {
        background: #007bff;
        color: white;
        border: none;
        padding: 10px 18px;
        border-radius: 8px;
        cursor: pointer;
        transition: 0.25s;
    }

        .theme-toggle:hover {
            background: #005fcc;
        }

    main {
        display: flex;
        justify-content: center;
        padding: 20px;
    }
</style>
