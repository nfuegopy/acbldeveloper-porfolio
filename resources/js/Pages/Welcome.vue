<script setup>
import { Head } from "@inertiajs/vue3";
// Importamos los componentes hijos que acabamos de crear
import TerminalSimulator from "@/Components/TerminalSimulator.vue";
import SocialLinks from "@/Components/SocialLinks.vue";
</script>

<template>
    <Head title="ACBLdeveloper - En Construcción" />

    <div
        class="min-h-screen bg-[#09090b] flex flex-col items-center justify-center p-4 font-mono text-center"
    >
        <div class="animate-fade-in-up">
            <h1
                class="text-4xl md:text-6xl font-bold tracking-tighter text-white mb-2"
            >
                ACBL<span class="text-emerald-500">developer</span>
            </h1>
            <p
                class="text-sm md:text-base text-gray-500 uppercase tracking-[0.2em] mb-2"
            >
                Antonio Cesar Barrios Leguizamon
            </p>
            <p class="text-xs text-emerald-600 uppercase tracking-widest">
                Fullstack Developer
            </p>
        </div>

        <TerminalSimulator />

        <SocialLinks />
    </div>
</template>

<style>
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
.animate-fade-in-up {
    animation: fadeInUp 0.8s ease-out forwards;
}
</style>
