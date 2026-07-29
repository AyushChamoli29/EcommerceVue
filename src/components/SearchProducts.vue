<script setup>
import { ref,defineEmits } from 'vue';
const searchValue=ref('')
const emit=defineEmits(['search-value-pass'])
const searchValuePass=()=>{
    emit('search-value-pass',searchValue.value)
}
</script>

<template>
<input type="text" id="searchValue" placeholder="Search product..." v-model="searchValue" @input="searchValuePass">
</template>

<style scoped>
#searchValue{
    height: 30px;
    border: 2px solid black;
    font-family: cursive;
    font-weight: bolder;
    width: 200px;
}
</style>