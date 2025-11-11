<script lang="ts">
  import { cell } from "../utilities/digit";
  import Cell from "./Cell.svelte";

  const { digit } = $props();
  const children = Array.from({ length: 24 }, (_, i) => i);
</script>

<div class="digit">
  {#each children as elem}
    <Cell rotations={cell(digit, elem)} />
  {/each}
</div>

<style>
  .digit {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(6, 1fr);
    gap: 0.125rem;
  }
</style>
