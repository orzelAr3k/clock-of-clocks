<script lang="ts">
  import Clock from "./lib/Clock.svelte";
  import { now, type Time } from "./utilities/time";

  let time: Time = $state(now());

  $effect(() => {
    const interval = setInterval(() => {
      time = now();
    }, 100);
    return () => {
      clearInterval(interval);
    };
  });
</script>

<main>
  <Clock {time} />
</main>

<style>
</style>
