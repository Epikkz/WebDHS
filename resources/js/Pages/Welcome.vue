<script setup>
import { Head, Link } from '@inertiajs/vue3';
import { ref, onMounted, onUnmounted, computed } from 'vue'
import Landing from '@/Components/Landing.vue';
import About from '@/Components/About.vue';
import Portfolio from '@/Components/Portfolio.vue';
import  Member from '@/Components/Member.vue';
import Footerdhs from '@/Components/footerdhs.vue';
import { defineProps } from 'vue';
</script>

<template>
    <Landing/>
    <About/>
    <Portfolio/>
    <Member/>
    <Footerdhs/>
</template>