<script setup>
import { defineProps, defineEmits } from "vue";
const props = defineProps({
  product: Object,
  showModal: Boolean,
});
const emit = defineEmits(["remove-modal"]);
const remove = () => {
  emit("remove-modal");
};
</script>

<template>
  <div id="modal" v-if="props.product && props.showModal">
    <button @click="remove">X</button>
    <div id="modalContent">
      <img :src="props.product.image" alt="PHOTO" />
      <h1>{{ props.product.title }}</h1>
      <p>PRICE : {{ props.product.price }}</p>
      <p>DESCRIPTION : {{ props.product.description }}</p>
      <p>
        RATING : {{ props.product.rating.rate }} ({{
          props.product.rating.count
        }})
      </p>
    </div>
  </div>
</template>

<style scoped>
#modal {
  position: fixed;
  inset: 0;
  background-color: burlywood;
  padding: 10px;
  font-family: cursive;
}
#modal img {
  background-color: #141414;
  height: 400px;
  width: 100%;
  object-fit: contain;
}
#modal button {
  height: 60px;
  width: 60px;
}
</style>
