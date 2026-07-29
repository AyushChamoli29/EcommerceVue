<script setup>
import { defineProps, computed, ref } from 'vue';
const props=defineProps({
    data:Array
})
const emit=defineEmits(['filter-value'])
const allCategories=computed(()=>{
    return new Set(props.data.map(item=>item.category));
})
const filterValue=ref('all')
const filterValueSend=()=>{
    emit('filter-value',filterValue.value)
}
</script>

<template>
<div id="filterbox">
    <select id="filter" @change="filterValueSend" v-model="filterValue">
        <option value="all">ALL</option>
        <option v-for="category in allCategories" :value="category">{{ category.toUpperCase() }}</option>
    </select>
</div>
</template>

<style scoped>
#filter{
    height: 30px;
    border: 2px solid black;
    font-family: cursive;
    font-weight: bolder;
    width: 200px;
}
</style>