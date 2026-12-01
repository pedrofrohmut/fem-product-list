<script lang="ts">
  import { onMount } from "svelte"

  import productsData from "../data.json"

  import type { Product } from "./types.ts"

  import ProductList from "./ProductList.svelte"
  import Cart from "./Cart.svelte"
  import ConfirmOrderModal from "./ConfirmOrderModal.svelte"

  const products = productsData.map((product, i) => ({ ...product, id: i + 1 })) as Array<Product>

  const initialCart = {
    amount: 0,
    items: [],
  }

  let cart = $state(initialCart)
  let showConfirmOrder = $state(false)

  const orderTotal = $derived.by(() =>  cart.items.reduce((acc, curr) => acc + (curr.price * curr.amount), 0))

  onMount(() => {
    const lsCart = localStorage.getItem("productListCart")
    if (lsCart) {
      cart = JSON.parse(lsCart)
    }
  })

  const updateLSCart = () => {
    localStorage.setItem("productListCart", JSON.stringify(cart))
  }

  const handleAddToCart = (product) => {
    if (product.amount >= 99) return

    cart.amount += 1

    // Increment existing item
    const productInCart = cart.items.some(item => item.id === product.id)
    if (productInCart) {
      cart.items = cart.items.map(item =>
        item.id !== product.id ? item : { ...item, amount: item.amount + 1 }
      )
      updateLSCart()
      return
    }

    // Add new item
    const { id, name, price, amount } = product
    cart.items = cart.items.concat({ id, name, amount: amount + 1, price, image: product.image.thumbnail })
    updateLSCart()
  }

  const handleRemoveFromCart = (product) => {
    const productInCart = cart.items.some(item => item.id === product.id)

    if (!productInCart) return

    cart.amount -= 1

    cart.items = cart.items.reduce((acc, curr) => {
      if (curr.id !== product.id) {
        return acc.concat(curr)
      }

      if (curr.amount > 1) {
        return acc.concat({ ...curr, amount: curr.amount - 1 })
      }

      return acc
    }, [])

    updateLSCart()
  }

  const handleConfirmOrder = () => {
    scroll(0, 0)
    showConfirmOrder = true
  }

  const handleResetCart = () => {
    showConfirmOrder = false
    cart = initialCart
    updateLSCart()
  }
</script>

<!-- <pre>{JSON.stringify(cart, null, 2)}</pre> -->

<div class="page-container">

  <div class="products-container">
    <div class="products-title">Desserts</div>
    <ProductList {products} {cart} {handleAddToCart} {handleRemoveFromCart} />
  </div>

  <Cart {cart} {handleConfirmOrder} {orderTotal} />

  {#if showConfirmOrder}
    <ConfirmOrderModal {cart} {orderTotal} {handleResetCart} />
  {/if}
</div>

<footer class="link-footer">
  <a href="https://pedrofrohmut.github.io/fem-projects/">Back to main</a>
</footer>

<style>
.page-container {
    --gap: 1.6rem;

    margin: 0 auto;
    padding: 2.5rem 0 5rem;
    max-width: 1200px;

    display: grid;
    grid-template-columns: 800px calc(400px - var(--gap));
    gap: var(--gap);

    @media (width < 400px) {
        grid-template-columns: 1fr;
        gap: 2.5rem;
    }
}

.products-title {
    font-size: 2.5rem;
    font-weight: var(--fw-bolder);
    margin-bottom: 2.5rem;

    @media (width < 400px) {
        padding-left: 1.5rem;
    }
}

.products-container {
    max-width: 800px;
}

.link-footer {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1rem 0;
    font-size: 0.8rem;
}
</style>
