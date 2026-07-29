<script setup>
import { ref, onMounted, computed } from "vue";
import HeadingStore from "@/components/HeadingStore.vue";
import DisplayProducts from "./components/DisplayProducts.vue";
import RibbonStore from "./components/RibbonStore.vue";
import ProductDetail from "./components/ProductDetail.vue";
import Cart from "./components/Cart.vue";
const fetchedData = ref([]);
const Filter_Value = ref("all");
const Search_Value = ref("");
const Sort_Value = ref("default");
const Product_Id = ref(null);
const showModal = ref(false);
const showCart = ref(false);
const cart = ref([]);
onMounted(async () => {
  const response = await fetch("https://fakestoreapi.com/products");
  const data = await response.json();
  fetchedData.value = [...data];
  cart.value = JSON.parse(localStorage.getItem("cart")) || [];
});
const FilterValue = (value) => {
  Filter_Value.value = value;
};
const SearchValue = (value) => {
  Search_Value.value = value;
};
const SortValue = (value) => {
  Sort_Value.value = value;
};
const displayedArray = computed(() => {
  let products = [...fetchedData.value];
  products = products.filter((item) => {
    return (
      item.title.toLowerCase().includes(Search_Value.value.toLowerCase()) &&
      (Filter_Value.value.toLowerCase() === "all" ||
        item.category.toLowerCase() === Filter_Value.value.toLowerCase())
    );
  });
  if (Sort_Value.value.toLowerCase() === "price high to low") {
    products.sort((a, b) => b.price - a.price);
  } else if (Sort_Value.value.toLowerCase() === "price low to high") {
    products.sort((a, b) => a.price - b.price);
  }
  return products;
});
const ProductIdPass = (value) => {
  Product_Id.value = value;
  showModal.value = true;
};
const product = computed(() => {
  return fetchedData.value.find((item) => item.id == Product_Id.value);
});
const RemoveModal = () => {
  showModal.value = false;
};
const AddToCart = (id) => {
  const item = fetchedData.value.find((thing) => thing.id === id);
  if (!item) {
    return;
  }
  const exist = cart.value.find((thing) => thing.id === item.id);
  if (exist) {
    exist.quantity++;
  } else {
    cart.value.push({
      id: item.id,
      title: item.title,
      image: item.image,
      price: item.price,
      quantity: 1,
    });
  }
  localStorage.setItem("cart", JSON.stringify(cart.value));
};
const goToCart = () => {
  showCart.value = true;
};
const CloseCart = () => {
  showCart.value = false;
};
const increaseQuantity = (id) => {
  for (const element of cart.value) {
    if (element.id === id) {
      element.quantity++;
    }
  }
  localStorage.setItem("cart", JSON.stringify(cart.value));
};
const decreaseQuantity = (id) => {
  for (let i = 0; i < cart.value.length; i++) {
    if (cart.value[i].id == id && cart.value[i].quantity > 0) {
      cart.value[i].quantity--;
      if (cart.value[i].quantity == 0) {
        cart.value.splice(i, 1);
      }
    }
  }
  localStorage.setItem("cart", JSON.stringify(cart.value));
};
const RemoveProductFromCart = (index) => {
  console.log("hii");
  cart.value.splice(index, 1);
  localStorage.setItem("cart", JSON.stringify(cart.value));
};
</script>

<template>
  <div id="container">
    <HeadingStore />
    <RibbonStore
      :data="fetchedData"
      @filter-Value="FilterValue"
      @search-value-pass="SearchValue"
      @sort-value-pass="SortValue"
      @go-to-cart="goToCart"
    />
    <DisplayProducts
      :data="displayedArray"
      @product-id="ProductIdPass"
      @add-to-cart="AddToCart"
    />
    <ProductDetail
      :product="product"
      :showModal="showModal"
      @remove-modal="RemoveModal"
    />
    <Cart
      :showCart="showCart"
      :cart="cart"
      @close-cart="CloseCart"
      @increase-quantity="increaseQuantity"
      @decrease-quantity="decreaseQuantity"
      @remove-product="RemoveProductFromCart"
    />
  </div>
</template>

<style scoped></style>
