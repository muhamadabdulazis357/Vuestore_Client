<template>
 <div>
   <div id="page-wrap" v-if="product">
      <h4 class="notif" v-if="notif">Item added successfully</h4>
      <div id="img-wrap">
         <img :src="`http://localhost:3000${product.imageUrl}`" :alt="product.name" />
      </div>
      <div id="product-details">
         <h1>{{ product.name }}</h1>
         <h3 id="price">${{ product.price }}</h3>
         <p>{{ product.averageRating }}</p>
         <p>{{ product.description }}</p>
         <button id="add-to-cart" @click="addToCart(product.code)">Add to Cart</button>
      </div>
   </div>

   <NotFound v-else />
 </div> 
</template>

<script>
import axios from 'axios';
import NotFound from '@/views/errors/NotFound.vue';

export default {
   components: {
      NotFound
   },
   data() {
      return {
         product: {},
         notif : false
      }
   },
   methods: {
      async addToCart(product) {
   await axios.post('http://localhost:3000/api/orders/user/1/add', {
      product: product
   });
   this.notif = true;
}
   },
   async created() {
      const code = this.$route.params.id;
      const result = await axios.get(`http://localhost:3000/api/products/${code}`);
      this.product = result.data;
   }
}
</script>

<style scoped>
  #page-wrap {
    margin-top: 16px;
    padding: 16px;
    max-width: 600px;
  }

  #img-wrap {
    text-align: center;
  }

   img {
      width: 400px;
      border-radius: 16px;
   }

  #product-details {
    padding: 16px;
    position: relative;
  }

  #add-to-cart {
    width: 100%;
  }

  #price {
    position: absolute;
    top: 24px;
    right: 16px;
  }

   .notif {
      background-color: #41B883;
      color: white;
      padding: 8px;
      border-radius: 8px;
      text-align: center;
   }
</style>