<template>
    <div>
        <slot />
        <button id="backToTop" type="button" aria-label="Back to top" @click="moveTo()">
            <fa :icon="['fas', 'chevron-up']" />
        </button>
    </div>
</template>

<script setup>
function moveTo() {
    window.scroll({
        top: 0,
        left: 0,
        behavior: "smooth"
    });
}
</script>

<style>
html {
    background: #f4f7fb;
}

body {
    font-size: 18px;
}

#backToTop {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    z-index: 10;
    display: grid;
    place-items: center;
    width: 3rem;
    height: 3rem;
    border: none;
    border-radius: 50%;
    background: #283c54;
    color: #fff;
    font-size: 1.1rem;
    cursor: pointer;
    opacity: 0.7;
    box-shadow: 0 6px 18px rgba(31, 48, 72, 0.25);
    transition: opacity 200ms ease-in, transform 200ms ease-in;
}

#backToTop:hover,
#backToTop:focus-visible {
    opacity: 1;
    transform: translateY(-2px);
}
</style>
