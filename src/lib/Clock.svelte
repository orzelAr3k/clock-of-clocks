<script lang="ts">
  import type { Time } from "../utilities/time";
  import Field from "./Field.svelte";

  const { time }: { time: Time } = $props();
</script>

<div class="clock">
  <Field time={time.hours} />
  <Field time={time.minutes} />
  <Field time={time.seconds} />
</div>

<style>
  .clock {
    display: flex;
    gap: var(--field-gap);
  }
</style>
