<script lang="ts">
    import { fade } from "svelte/transition";
    import type { WrappedUser } from "./preprocess";

    interface Props {
        data: WrappedUser;
    }

    let { data }: Props = $props();
</script>

<div>
    <h1 class="text-center" in:fade>
        These were your rarest finds...
    </h1>
    {#each data.rarityTopFive as fish, index}
        <div class="inline-block" in:fade|global={{ delay: index * 1000 + 1000}}>
            {@html fish.image}
            {fish.countGlobal} others were caught this year (all time: {fish.countGlobalAllTime})
        </div>
    {/each}
</div>
