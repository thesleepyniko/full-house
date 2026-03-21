<script lang="ts">
    import DialougeBox from '$lib/components/DialougeBox.svelte';

    let typingDone = $state(false);
</script>

<div class="scanlines">
    <div class="jpg"></div>
</div>

<svelte:window onclick={typingDone ? () => { window.location.href = "/"; } : null} />

<div class="content">
    <DialougeBox
        name="Orpheus"
        subtitle="she seems a little concerned..."
        text={"You seem lost...\nThis page doesn't exist. Let me help you get back."}
        ondone={() => { typingDone = true }}
    >
        {#snippet footer(done)}
            <div class="choices" class:visible={done}>
                <i>Click anywhere to go home.</i>
            </div>
        {/snippet}
    </DialougeBox>
</div>

<style>
    .choices {
        display: flex;
        justify-content: flex-end;
        gap: 1.5rem;
        margin-top: auto;
        padding-top: 1rem;
        opacity: 0;
        transition: opacity 0.5s ease;
    }
    .choices.visible {
        opacity: 1;
    }

    /* Scanlines */
    .scanlines {
        overflow: hidden;
        position: relative;
    }
    .scanlines:before,
    .scanlines:after {
        display: block;
        pointer-events: none;
        content: "";
        position: absolute;
    }
    .scanlines:before {
        width: 100%;
        height: 2px;
        z-index: 2147483649;
        background: rgba(0, 0, 0, 0.3);
        opacity: 0.75;
        animation: scanline 8s linear infinite;
    }
    .scanlines:after {
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        z-index: 2147483648;
        background: linear-gradient(
            to bottom,
            transparent 50%,
            rgba(0, 0, 0, 0.3) 51%
        );
        background-size: 100% 4px;
        animation: scanlines 1.25s steps(60) infinite;
    }
    @keyframes scanline {
        0% { transform: translate3d(0, 200000%, 0); }
    }
    @keyframes scanlines {
        0% { background-position: 0 50%; }
    }
    div {
        margin: 0;
        padding: 0;
    }
    div.scanlines {
        position: fixed;
        inset: 0;
        z-index: 0;
    }
    .content {
        position: relative;
        z-index: 1;
    }
    div .jpg {
        width: 100vw;
        height: 100vh;
        border: none;
    }
    .jpg {
        background: url("https://upload.wikimedia.org/wikipedia/commons/thumb/a/aa/Philips_PM5544.svg/800px-Philips_PM5544.svg.png")
            no-repeat;
        background-size: cover;
    }
    .scanlines {
        position: relative;
        background: #1b1b1b;
    }
    @media (prefers-reduced-motion: reduce) {
        .scanlines:before,
        .scanlines:after {
            animation: none;
            opacity: 0.2;
        }
    }

    /* reminder that global literally means global */
    :global(html, body) {
        margin: 0;
        padding: 0;
        font-family: 'JetBrains Mono', monospace;
    }
</style>
