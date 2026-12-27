<script setup>
import { ref } from 'vue';

const hideContent = ref(false);

function toggleMessage() {
  hideContent.value = !hideContent.value;
}
</script>

<style scoped>
.bottom-modal-wrapper {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 9;
  background-color: #000;
  color: #fff;
  border-radius: 16px 16px 0 0;
  transform: translateY(100%);
  transition: transform 0.3s ease;
  overflow-y: auto;
}
.active-sheet {
  transform: translateY(0);
}
/* .bottom-modal-wrapper:has(.dragging) {
  transition: none;
} */
.bottom-modal-wrapper .bottom-modal {
  width: 100%;
}
.modal-handle {
  height: 30px;
  display: flex;
  justify-content: center;
  align-items: center;

  cursor: grab;
  touch-action: none;
  user-select: none;
}
.modal-handle.modal-handle-active:hover {
  cursor: grabbing;
}
</style>

<template>
  <div>
    <button v-on:click="toggleMessage()">toggle button</button>
    <div class="content">
      <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ea, officia non? Ratione porro expedita explicabo, ab,
        sed quae quos fugiat soluta voluptatibus sequi impedit maxime dicta debitis? Aliquam, explicabo optio?</p>
    </div>
  </div>
</template>