<script lang="ts">
  import Digit from "./Digit.svelte";

  const { time } = $props();
</script>

<div class="pair">
  <Digit digit={time[0]} />
  <Digit digit={time[1]} />
</div>

<style>
  .pair {
    display: flex;
    gap: 0.125rem;
  }
</style>
