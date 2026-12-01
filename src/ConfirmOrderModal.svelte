<script lang="ts">
  import { fixPrice } from "./utils.ts"
  const { cart, orderTotal, handleResetCart } = $props()
</script>

<div class="overlay">
  <div class="modal">
    <img class="modal-confirm-icon" alt="" src="assets/images/icon-order-confirmed.svg" />

    <div class="modal-title">Order Confirmed</div>
    <div class="modal-subtitle">We hope you enjoy your food!</div>

    <div class="items-wrapper">
      <div class="item-list">
        {#each cart.items as item}
          <div class="item-card">
            <div class="item-left">
              <img class="item-image" alt="item image" src={item.image} />

              <div class="item-details">
                <div class="item-name">{item.name}</div>
                <span class="item-amount">{item.amount} x </span>
                <span class="item-price"> $ {fixPrice(item.price)}</span>
              </div>
            </div>

            <div class="item-total">$ {fixPrice(item.amount * item.price)}</div>
          </div>
        {/each}
      </div>

      <div class="modal-total">
        <span>Order Total</span>
        <span class="modal-total-price">$ {fixPrice(orderTotal)}</span>
      </div>
    </div>

    <button class="reset-button" onclick={handleResetCart}>Start New Order</button>
  </div>
</div>

<style>
.overlay {
    background-color: rgba(49 49 49 / 0.8);
    position: fixed;
    inset: 0 0 0 0;

    display: flex;
    justify-content: center;
    align-items: center;
}

.modal {
    background-color: #fff;
    border-radius: 0.6rem;
    padding: 2.5rem;
    width: 600px;

    @media (width < 400px) {
        padding: 1.5rem;
        padding-top: 2.5rem;
    }
}

.modal-confirm-icon {
    margin-bottom: 1.25rem;
}

.modal-title {
    font-size: 2.6rem;
    font-weight: var(--fw-bolder);
    margin-bottom: 0.5rem;
}

.modal-subtitle {
    color: var(--clr-rose-500);
    margin-bottom: 2.0rem;
}

.items-wrapper {
    background-color: var(--clr-rose-50);
    padding: 1.5rem;
    border-radius: 0.4rem;
    margin-bottom: 2rem;
}

.item-card {
    border-bottom: 1px solid var(--clr-rose-100);
    padding-bottom: 1.125rem;
    margin-bottom: 1.125rem;

    display: flex;
    justify-content: space-between;
    align-items: center;
}

.item-left {
    font-size: var(--fs-small);
    display: flex;
    gap: 1.0rem;
    align-items: center;

    /* border: 1px dashed red; */
}

.item-image {
    height: 50px;
    border-radius: 0.25rem;
}

.item-name {
    font-weight: var(--fw-bold);
    margin-bottom: 0.6rem;
}

.item-amount {
    font-weight: var(--fw-bold);
    color: var(--clr-red);
    margin-right: 0.8rem;
}

.item-price {
    color: var(--clr-rose-500);
}

.item-total {
    font-weight: var(--fw-bold);
}

.modal-total {
    font-size: var(--fs-small);

    display: flex;
    justify-content: space-between;
    align-items: center;
}

.modal-total-price {
    font-size: var(--fs-large);
    font-weight: var(--fw-bolder);
}

.reset-button {
    background-color: var(--clr-red);
    color: var(--clr-rose-100);
    border: 0;
    border-radius: 2rem;
    width: 100%;
    padding: 20px 0;
    font-size: var(--fs-regular);
    font-weight: var(--fw-bold);
    line-height: 1;
}
</style>
