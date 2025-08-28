<script setup>
const products = [
  { id: 1, name: 'Vue T-Shirt', price: '$20' },
  { id: 2, name: 'Vue Mug', price: '$10' },
  { id: 3, name: 'Vue Sticker Pack', price: '$5' }
]
</script>

<template>
  <div>
    <h1>Products</h1>
    <ul>
      <li v-for="product in products" :key="product.id">
        {{ product.name }} - <strong>{{ product.price }}</strong>
      </li>
    </ul>
  </div>
</template>
