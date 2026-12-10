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
        Your most common fish looked like this...
    </h1>
    {#each data.frequencyTopFive as fish, index}
        <div class="inline-block" in:fade|global={{ delay: index * 1000 + 1000}}>
            {@html fish.image}
            x{fish.count}
        </div>
    {/each}
</div>
