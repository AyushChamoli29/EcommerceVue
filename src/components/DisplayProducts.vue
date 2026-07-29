<script setup>
import { defineProps, defineEmits } from "vue";
const props = defineProps({
  data: Array,
});
const emit = defineEmits(["product-id", "add-to-cart"]);
const ProductDetailPass = (ProductID) => {
  emit("product-id", ProductID);
};
const addToCart = (ProductID) => {
  emit("add-to-cart", ProductID);
};
</script>

<template>
  <div id="gridCards">
    <div
      class="card"
      v-for="value in props.data"
      :key="value.id"
      @click="ProductDetailPass(value.id)"
    >
      <div id="imagebox">
        <img :src="value.image" alt="IMAGE OF THE PRODUCT" />
      </div>
      <div id="databox">
        <h4>{{ value.title }}</h4>
        <p>PRICE : ${{ value.price }}</p>
        <p>RATING : {{ value.rating.rate }} ({{ value.rating.count }})</p>
      </div>
      <button @click.stop="addToCart(value.id)">ADD TO CART</button>
    </div>
  </div>
</template>

<style scoped>
#gridCards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
.card {
  border: 3px solid black;
  padding: 10px;
  background-color: burlywood;
  font-family: cursive;
  font-weight: bold;
  box-shadow: 10px 10px 8px #888888;
}
.card img {
  height: 200px;
  width: 100%;
  object-fit: contain;
}
.card h4 {
  font-family: cursive;
}
#imagebox {
  background-color: #141414;
}
</style>
