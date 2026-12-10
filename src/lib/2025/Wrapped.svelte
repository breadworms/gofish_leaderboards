<script lang="ts">
    import type { Component } from "svelte";
    import type { WrappedUser } from "./preprocess";
    import IntroductionSummary from "./IntroductionSummary.svelte";
    import SizeSummary from "./SizeSummary.svelte";
    import FrequencySummary from "./FrequencySummary.svelte";
    import RaritySummary from "./RaritySummary.svelte";
    import GeneralSummary from "./GeneralSummary.svelte";
    import ClosingSummary from "./ClosingSummary.svelte";
    import ParticleOverlay from "#lib/ParticleOverlay.svelte";
    import { page } from "$app/state";
    import { dev } from "$app/env";

    let summaries: Component<{ data: WrappedUser }>[] = [
        IntroductionSummary,
        SizeSummary,
        FrequencySummary,
        RaritySummary,
        GeneralSummary,
        ClosingSummary
    ];
    let selected = $state(0);
    let SelectedSummary = $derived(summaries[selected]);
    let particles: ParticleOverlay;

    async function getData(): Promise<WrappedUser> {
        const id = page.url.searchParams.get("id");
        const res = await fetch(`https://data.gofish.lol/wrapped/2025/${id}.json`);

        if (!res.ok) {
            throw new Error(res.status.toString());
        }

        return res.json();
    }

    function nextSummary() {
        selected += 1;
    }
</script>

<ParticleOverlay
    bind:this={particles}
    bubbleImages={Array.from({ length: 6 }, (_, i) => `/bubble${i + 1}.png`)}
/>

<div class="text-white bg-gray-950 h-screen" onscroll={() => particles.burst()}>
    <div class="h-screen p-4 flex flex-col items-center justify-center">
        {#await getData()}
            <div>Loading...</div>
        {:then data}
            <SelectedSummary {data} />
            {#if selected < summaries.length - 1}
                <button class="absolute bottom-0 bg-gray-800 px-2 py-1 my-2 rounded" onclick={nextSummary}>
                    next
                </button>
            {/if}
        {:catch e}
            {#if dev}
                <div class="text-red-400">{e}</div>
            {:else}
                <div>No user found.</div>
            {/if}
        {/await}
    </div>
</div>
