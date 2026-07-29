<script setup>
import { defineProps, defineEmits } from "vue";
import FilterByCategory from "./FilterByCategory.vue";
import SearchProducts from "./SearchProducts.vue";
import SortProducts from "./SortProducts.vue";
const props = defineProps({
  data: Array,
});
const emit = defineEmits([
  "filter-Value",
  "search-value-pass",
  "sort-value-pass",
  "go-to-cart",
]);
const FilterValue = (value) => {
  emit("filter-Value", value);
};
const SearchValue = (search_value) => {
  emit("search-value-pass", search_value);
};
const SortValue = (sort_value) => {
  emit("sort-value-pass", sort_value);
};
const goToCart = () => {
  emit("go-to-cart");
};
</script>

<template>
  <div id="ribbon">
    <FilterByCategory :data="props.data" @filter-value="FilterValue" />
    <SearchProducts @search-value-pass="SearchValue" />
    <SortProducts @sort-value-pass="SortValue" />
    <button id="cartButton" @click="goToCart">CART</button>
  </div>
</template>

<style scoped>
#ribbon {
  display: flex;
  justify-content: space-around;
  align-items: center;
  margin: 10px;
  padding: 10px;
  border: 2px solid black;
  background-color: burlywood;
}
#cartButton {
  height: 30px;
  border: 2px solid black;
  font-family: cursive;
  font-weight: bolder;
  width: 200px;
}
@media (max-width: 1024px) {
  #ribbon {
    flex-wrap: wrap;
    gap: 20px;
  }
}
</style>
