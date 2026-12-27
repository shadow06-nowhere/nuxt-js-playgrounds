<script setup>
import { ref } from 'vue';

/** variable declarations */
const isModalOpen = ref(false);
/**
 * currentTouchY: capture current draggable point value
 */
const currentTouchY = ref(0);
const startDragging = ref(false);
/**
 * positionY: initialClientY
 */
const initialClientY = ref(0);
/** 
 * deltaY: difference of start touch point and dragged touch point 
 * If initial touchY position 500 > currentY position 400 then modal height increases and delta is position value;
 * If initial touchY position 500 < currentY position 600 then modal height decreases and deleta is negation value;
 * If both values are at same point then delta value is zero
 * 
 * */
const deltaY = ref(0);
const wrapperHeight = ref(0);
const newWrapperHeight = ref(0);
const activePointerId = ref(null);


/** DOM elements */
const wrapper = ref(null);
const minHeight = 150;

/** fn */
function toggleModal() {
    isModalOpen.value = !isModalOpen.value;
    if (!isModalOpen.value) {
        wrapperHeight.value = 0;
        setBottomWrapperModalCurrentHeight(0)
    }
}
function setBottomWrapperModalCurrentHeight(deltaY) {
    if (!wrapper.value) return false;
    const newHeight = wrapperHeight.value - deltaY;
    const maxHeight = window.innerHeight * 0.9;

    /** restrict the modal height within a minimum and maximum boundary */
    newWrapperHeight.value = Math.min(
        Math.max(newHeight, minHeight),
        maxHeight
    );
    /** set wrapper height */
    // wrapper.value.style.height = newHeight + 'px';
    wrapper.value.style.height = `${newWrapperHeight.value}px`;
}

/** pointerDown event: capture the users touch point */
function pointerDownHandler(event) {
    if (!wrapper.value) return false;

    startDragging.value = true;
    console.log("event.currentTarget", event.currentTarget);
    activePointerId.value = event.pointerId;

    event.currentTarget.setPointerCapture(event.pointerId);

    initialClientY.value = event.clientY;

    /** get actual wrapper height */
    wrapperHeight.value = wrapper.value.clientHeight;

    /** set wrapper height */
    // wrapperHeight.value = wrapper.value.clientHeight ?? wrapperHeight.value;
    // deltaY.value = event.clientY - event.clientY;

    // Reset values for new dragging operation
    currentTouchY.value = event.clientY;
    deltaY.value = 0;
    newWrapperHeight.value = wrapperHeight.value;

    console.log("pointerDownHandler => ", event.currentTarget.setPointerCapture)
}

function pointerMoveHandler(event) {
    if (
        !startDragging.value ||
        !wrapper.value ||
        activePointerId.value !== event.pointerId
    ) return false;

    currentTouchY.value = event.clientY;
    // deltaY.value = (initialClientY.value > currentTouchY.value) ? (currentTouchY.value - initialClientY.value) : (initialClientY.value - currentTouchY.value);
    deltaY.value = currentTouchY.value - initialClientY.value;
    setBottomWrapperModalCurrentHeight(deltaY.value);
}

function pointerUpHandler(event) {
    if (activePointerId.value !== event.pointerId) return;

    startDragging.value = false;
    activePointerId.value = null;

    if (wrapper.value) {
        wrapperHeight.value = wrapper.value.clientHeight;
    }
}

function lostPointerCaptureHandler(event) {
    if (activePointerId.value !== event.pointerId) return;

    startDragging.value = false;
    activePointerId.value = null;
}

</script>

<style scoped>
button {
    background-color: #f3f3f3;
    border: 0px;
    box-shadow: 1px 1px 1px #fff;
    -wekit-box-shadow: 1px 1px 1px #fff;
    -ms-box-shadow: 1px 1px 1px #fff;
    -moz-box-shadow: 1px 1px 1px #fff;
    display: flex;
    padding: 10px 15px;
    text-transform: uppercase;
    text-align: center;
    vertical-align: middle;
    width: auto;
}
button:hover {
    box-shadow: 3px 0px 5px 0px #222;
    -wekit-box-shadow: 3px 0px 5px 0px #222;
    -ms-box-shadow: 3px 0px 5px 0px #222;
    -moz-box-shadow: 3px 0px 5px 0px #222;
    cursor: pointer;
}

/* modal css */
.bottomsheet-modal-wrapper {
    background-color: #222;
    box-sizing: border-box;
    bottom: -100%;
    color: #fff;
    display: flex;
    font-family: fantasy;
    flex-direction: column;
    left: 0;
    margin: 0 auto;
    position: fixed;
    padding: 10px 15px;
    right: 0;
    height: calc(100% - 75%);
    overflow: hidden;
    overflow-y: scroll;
    width: calc(100% - 25%);
    z-index: 99;
}
.sheet-handle {
    background-color: #999;
    border-radius: 4px 6px;
    border: 0px;
    cursor: grab;
    height: 0px;
    margin: 0 auto;
    padding: 3px;
    touch-action: none;
    user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    width: 40px;
}
.sheet-handle:hover {
    cursor: grabbing;
    user-select: none;
}
.modalOpen {
    bottom: 0;
    transform: translateY(0%);
}
.mt-6 {
    margin: 0;
    margin-top: 6rem;
}
.overlay-bootomsheet-modal-wrapper {
    background: rgba(0, 0, 0, 0.5);
    inset: 0;
    position: fixed;
    z-index: 98;
}
</style>

<template>
    <div>
        <button v-on:click="toggleModal()">show modal</button>

        <div class="print mt-6">
            currentTouchY: {{ currentTouchY }}
            <hr />
            initialClientY: {{ initialClientY }}
            <hr />
            deltaY: {{ deltaY }}
            <hr />
            wrapperHeight: {{ wrapperHeight }}
        </div>
    </div>
    <div class="bottomsheet-vue">
        <div v-if="isModalOpen" v-on:click="toggleModal()" class="overlay-bootomsheet-modal-wrapper"></div>
        <!-- Modal -->
        <div ref="wrapper" class="bottomsheet-modal-wrapper" :class="[Boolean(isModalOpen) ? 'modalOpen' : '']">
            <div class="body-wrapper"></div>
            <div class="sheet-handle" id="draggableHandle" @pointerdown="pointerDownHandler"
                @pointermove="pointerMoveHandler" @pointerup="pointerUpHandler" @pointercancel="pointerUpHandler"
                @lostpointercapture="lostPointerCaptureHandler"></div>
            <div class="bottomsheet-modal-content">
                <h2>The heading here</h2>
                <span>we have some text for sub heading</span>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Deleniti repellendus ratione, aspernatur
                    quos quis possimus veniam iusto libero, explicabo aperiam voluptas totam et id eligendi nam esse
                    autem itaque maxime.</p>
                <span>sub title 2 </span>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Deleniti repellendus ratione, aspernatur
                    quos quis possimus veniam iusto libero, explicabo aperiam voluptas totam et id eligendi nam esse
                    autem itaque maxime.</p>
            </div>
        </div>
    </div>
</template>