<script setup>
import { ref, defineEmits } from "vue";
const sortvalue = ref("default");
const emit = defineEmits(["sort-value-pass"]);
const sortValuePass = () => {
  emit("sort-value-pass", sortvalue.value);
};
</script>

<template>
  <div id="sorting">
    <select id="sort" v-model="sortvalue" @change="sortValuePass">
      <option value="default">DEFAULT</option>
      <option value="price high to low">PRICE HIGH TO LOW</option>
      <option value="price low to high">PRICE LOW TO HIGH</option>
    </select>
  </div>
</template>

<style scoped>
#sort {
  height: 30px;
  border: 2px solid black;
  font-family: cursive;
  font-weight: bolder;
  width: 200px;
}
</style>
