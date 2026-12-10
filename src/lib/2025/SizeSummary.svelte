<script lang="ts">
    import type { WrappedUser } from "./preprocess";
    import { fade } from "svelte/transition";

    interface Props {
        data: WrappedUser;
    }

    let { data }: Props = $props();
</script>

<div>
    <h1 class="text-center" in:fade>
        These were your biggest fish...
    </h1>
    {#each data.sizeTopFive as fish, index}
        <div class="inline-block" in:fade|global={{ delay: index * 1000 + 1000}}>
            {@html fish.image}
            {fish.weight} lbs
        </div>
    {/each}
</div>
