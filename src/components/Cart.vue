<script setup>
import { defineProps, defineEmits, computed } from "vue";
const props = defineProps({
  showCart: Boolean,
  cart: Array,
});
const emit = defineEmits([
  "close-cart",
  "decrease-quantity",
  "increase-quantity",
  "remove-product",
]);
const closeCart = () => {
  emit("close-cart");
};
const increment = (id) => {
  emit("increase-quantity", id);
};
const decrement = (id) => {
  emit("decrease-quantity", id);
};
let TotalBill = computed(() => {
  let total = 0;
  for (const element of props.cart) {
    total += element.price * element.quantity;
  }
  return total.toFixed(2);
});
const removeProduct = (index) => {
  emit("remove-product", index);
};
</script>

<template>
  <div id="cartbox" v-if="props.showCart">
    <button @click="closeCart">CLOSE CART</button>
    <h1 v-if="!props.cart.length">CART IS EMPTY</h1>
    <div class="cartCard" v-for="(item, index) in props.cart">
      <img :src="item.image" alt="PHOTO" />
      <p>{{ item.title }}</p>
      <p>Price : ${{ item.price }}</p>
      <button @click="decrement(item.id)">-</button>
      <p>Quantity : {{ item.quantity }}</p>
      <button @click="increment(item.id)">+</button>
      <button id="removeButton" @click="removeProduct(index)">
        REMOVE PRODUCT
      </button>
    </div>
    <h1 v-if="props.cart.length">
      TOTAL BILL : {{ TotalBill }} <br />
      <br />
      <button id="checkoutButton">CHECKOUT</button>
    </h1>
  </div>
</template>

<style scoped>
#cartbox {
  position: fixed;
  inset: 0;
  background-color: burlywood;
  overflow-y: auto;
  padding: 10px;
}
.cartCard {
  display: flex;
  justify-content: left;
  align-items: center;
  gap: 50px;
  margin: 20px;
  padding: 20px;
  border: 2px solid black;
  background-color: white;
  flex-wrap: wrap;
}
.cartCard img {
  height: 80px;
  width: auto;
  object-fit: contain;
}
#checkoutButton {
  background-color: royalblue;
  color: white;
  border: 2px solid black;
  height: 50px;
  font-size: large;
  font-family: cursive;
  font-weight: bold;
  padding: 10px;
}
#removeButton {
  background-color: burlywood;
  border: 2px solid black;
  padding: 5px;
  font-family: cursive;
  font-weight: bold;
}
</style>
