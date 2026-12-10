<script lang="ts">
    import type { WrappedUser } from "./preprocess";
    import { fade } from "svelte/transition";

    interface Props {
        data: WrappedUser;
    }

    let { data }: Props = $props();
</script>

<div class="ml-[10%]">
    <h1 class="text-3xl" in:fade>Ahoy {data.name}!</h1>
    <p in:fade={{ delay: 1000 }}>
        This is your 2026 wrapped.
    </p>
</div>
