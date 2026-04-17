<script setup>
defineProps(['id', 'descrisao', 'status'])
defineEmits(['editar', 'excluir'])
</script>

<template>

    <li>
        {{ descrisao }}
        <a href="#" @click.prevent="$emit('excluir', id)">Excluir</a>
    </li>

</template>

<style scoped>

</style>