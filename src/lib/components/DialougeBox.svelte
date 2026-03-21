<!-- got tired of copying the code over nad over again so you get unnecessarily long and probably terrible dialouge box component -->
<script lang="ts">
    import type { Snippet } from 'svelte';

    type Segment = { text: string; class?: string; italic?: boolean };

    let {
        name,
        subtitle,
        segments = [],
        text = '',
        speed = 20,
        image = 'https://raw.githubusercontent.com/hackclub/dinosaurs/refs/heads/main/dino_handing_docs.png',
        imageAlt = 'Orpheus',
        footer,
        ondone,
        instant = false,
        compact = false,
    }: {
        name: string;
        subtitle?: string;
        segments?: Segment[];
        text?: string;
        speed?: number;
        image?: string;
        imageAlt?: string;
        footer?: Snippet<[boolean]>;
        ondone?: () => void;
        instant?: boolean;
        compact?: boolean;
    } = $props();

    let resolvedSegments = $derived<Segment[]>(segments.length > 0 ? segments : [{ text }]);
    let totalChars = $derived(resolvedSegments.reduce((sum, s) => sum + s.text.length, 0));
    let visibleChars = $state(0);
    let typingDone = $state(false);

    function visibleText(seg: Segment, charsSoFar: number): string {
        const start = charsSoFar;
        const end = start + seg.text.length;
        if (visibleChars <= start) return '';
        if (visibleChars >= end) return seg.text;
        return seg.text.slice(0, visibleChars - start);
    }

    function skip() {
        if (!typingDone) {
            visibleChars = totalChars;
            typingDone = true;
            ondone?.();
        }
    }

    $effect(() => {
        if (instant) {
            visibleChars = totalChars;
            typingDone = true;
            ondone?.();
            return;
        }
        visibleChars = 0;
        typingDone = false;
        const interval = setInterval(() => {
            visibleChars++;
            if (visibleChars >= totalChars) {
                typingDone = true;
                clearInterval(interval);
                ondone?.();
            }
        }, speed);
        return () => clearInterval(interval);
    });
</script>

<div class="orpheus-container" class:compact onclick={skip}>
    <img src={image} alt={imageAlt}>
    <div class="dialouge-container">
        <h2 class="orpheus-text">{name}</h2>
        {#if subtitle}
            <i class="subtitle">{subtitle}</i>
        {/if}
        <div class="dialouge-text-wrapper">
            <p class="dialouge-sizer" aria-hidden="true">{#each resolvedSegments as seg (seg.text)}{seg.text}{/each}</p>
            <p class="dialouge-typed">
                {#each resolvedSegments as seg, i (seg.text)}
                    {@const offset = resolvedSegments.slice(0, i).reduce((s, x) => s + x.text.length, 0)}
                    {#if seg.italic}
                        <em class={seg.class ?? ''}>{visibleText(seg, offset)}</em>
                    {:else}
                        <span class={seg.class ?? ''}>{visibleText(seg, offset)}</span>
                    {/if}
                {/each}
            </p>
        </div>
        {#if footer}
            {@render footer(typingDone)}
        {/if}
    </div>
</div>

<style>
    .orpheus-text {
        color: #AA706F;
    }

    .heidi-text {
        color: #424AE4;
    }

    .orpheus-container {
        display: grid;
        grid-template-columns: 1fr 2fr;
        gap: 1rem;
        padding: 1rem;
        max-width: min(1100px, 90vw);
        margin: auto;
        color: white;
        align-content: center;
        min-height: 100vh;
    }

    .orpheus-container.compact {
        min-height: 0;
    }

    .dialouge-container {
        background-color: #2a2930;
        padding: 20px;
        display: flex;
        flex-direction: column;
    }

    .dialouge-container h2 {
        margin: 0 0 0.25rem;
    }

    .dialouge-container i {
        display: block;
        margin: 0 0 0.35rem;
        font-size: 0.8em;
    }

    .dialouge-container p {
        margin: 0;
    }

    .dialouge-text-wrapper {
        position: relative;
    }
    .dialouge-sizer {
        visibility: hidden;
        white-space: pre-wrap;
    }
    .dialouge-typed {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        white-space: pre-wrap;
    }

    .orpheus-container img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }

    .orpheus-container.compact img {
        height: auto;
    }
</style>
