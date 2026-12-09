<script lang="ts">
    import { dev } from "$app/env";
    import { USER_MAP } from "#lib";
    import { slide } from "svelte/transition";
    import { marked, Renderer } from "marked";
    import twemoji from "@twemoji/api";

    interface Props {
        /** a direct url to a markdown file to render */
        url: string;
        /** whether or not links to user profiles will be included in the rendered markdown */
        profileLinks?: boolean;
    }

    let { url, profileLinks = true }: Props = $props();

    async function request(url: string): Promise<string> {
        const res = await fetch(url);
        if (!res.ok) {
            let err = new Error(`request to ${url} failed: ${res.status}`);
            if (dev) {
                console.warn(err);
            }
            throw err;
        }
        return res.text();
    }

    const getRenderer = USER_MAP.then((map) => {
        const renderer = new Renderer();

        renderer.text = function({ text }) {
            return twemoji.parse(text);
        };

        if (profileLinks) {
            renderer.tablecell = function({ header, text, tokens }) {
                // TODO: modify the html
                // const parser = new DOMParser()
                // const doc = parser.parseFromString(token.text, "text/html")
                const type = header ? "th" : "td";
                const maybeLogin = text.trim().replace(/\*$/, "");
                if (map.get(maybeLogin)) {
                    return `<${type}><a href="/profile/?user=${maybeLogin}">${text}</a></${type}>`;
                }
                return `<${type}>${this.parser.parseInline(tokens)}</${type}>`;
            }
        }

        return renderer;
    });
</script>

{#await Promise.all([request(url), getRenderer])}
    <div>Loading...</div>
{:then [resp, renderer]}
    <div in:slide={{ duration: 250 }}>
        {@html marked.parse(resp, { renderer })}
    </div>
{:catch e}
    {#if dev}
        <div class="text-red-400">{e}</div>
    {/if}
{/await}
