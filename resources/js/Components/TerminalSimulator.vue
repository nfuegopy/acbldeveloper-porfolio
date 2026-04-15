<script setup>
import { ref, onMounted } from "vue";

const lines = ref([]);

// Logs personalizados con la información de tu CV
const terminalLogs = [
    "> Inicializando servidor principal de ACBLdeveloper...",
    "> Autenticando usuario: Antonio Cesar Barrios Leguizamon... [OK]",
    "> Cargando perfil de Desarrollador Fullstack...",
    "> Descomprimiendo módulos Backend: .NET, Node.js, PHP, Spring Boot...",
    "> Instalando dependencias Frontend: Vue.js...",
    "> Sincronizando repositorios móviles: Flutter & Dart...",
    "> Estableciendo conexión con bases de datos: SQL, Oracle, PostgreSQL...",
    "> Verificando experiencia en AWS y Azure Cloud... [ÉXITO]",
    "> Importando historial laboral: Berkemeyer, NSA, Cooperativa 24 de Octubre...",
    "> Preparando constructor interactivo de CVs...",
    "> Estado del sistema: EN CONSTRUCCIÓN 🚧",
    "> Tiempo estimado para despliegue: Calculando...",
];

onMounted(() => {
    let i = 0;
    const interval = setInterval(() => {
        if (i < terminalLogs.length) {
            lines.value.push(terminalLogs[i]);
            i++;
        } else {
            clearInterval(interval);
        }
    }, 750);
});
</script>

<template>
    <div
        class="w-full max-w-3xl bg-[#18181b] rounded-xl border border-gray-800 shadow-[0_0_50px_rgba(16,185,129,0.1)] overflow-hidden mt-8"
    >
        <div
            class="bg-[#27272a] px-4 py-3 flex items-center gap-2 border-b border-gray-800"
        >
            <div class="w-3 h-3 rounded-full bg-red-500"></div>
            <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
            <div class="w-3 h-3 rounded-full bg-emerald-500"></div>
            <span class="ml-4 text-xs text-gray-400 font-sans tracking-wide"
                >root@acbldeveloper:~# init_profile</span
            >
        </div>

        <div class="p-6 h-80 overflow-y-auto text-sm md:text-base text-left">
            <div
                v-for="(line, index) in lines"
                :key="index"
                class="mb-2 font-mono"
                :class="{
                    'text-gray-300': index < terminalLogs.length - 2,
                    'text-emerald-400 font-semibold':
                        index === terminalLogs.length - 2,
                    'text-yellow-400': index === terminalLogs.length - 1,
                }"
            >
                {{ line }}
            </div>
            <div
                class="inline-block w-2.5 h-5 bg-emerald-500 animate-pulse align-middle mt-1 ml-1"
            ></div>
        </div>
    </div>
</template>
