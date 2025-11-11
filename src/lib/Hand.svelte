<script lang="ts">
  const { rotation } = $props();
</script>

<div class="hand" style:rotate={rotation + "deg"}></div>

<style>
  .hand {
    width: 50%;
    height: var(--cell-border-size);
    background-color: var(--hand-color);
    position: absolute;
    transform-origin: center left;
    top: 50%;
    left: 50%;
    translate: 0% -50%;
    rotate: 135deg;
    transition: rotate 250ms;
  }
</style>
