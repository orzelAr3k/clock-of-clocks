<script lang="ts">
  import Dot from "./Dot.svelte";
  import Hand from "./Hand.svelte";

  const { rotations } = $props();
</script>

<div class="cell">
  <Dot />
  <Hand rotation={rotations[0]} />
  <Hand rotation={rotations[1]} />
</div>

<style>
  .cell {
    height: var(--cell-size);
    width: var(--cell-size);
    position: relative;
    background-color: var(--cell-background-color);
    border: var(--cell-border-size) solid var(--cell-border-color);
    border-radius: 1000px;
  }
</style>
