<script lang="ts">
    import { browser } from '$app/environment';
    import { fade } from 'svelte/transition';
    import logo from '$lib/assets/logo.svg';
    import items from '$lib/assets/itemspreview.png';
    import DialougeBox from '$lib/components/DialougeBox.svelte';
    import orphflag from '$lib/assets/flag-orpheus-left.svg';

    const skipDialogue = browser && document.cookie.includes('skipDialogue=true');
    let initialActionPrompt = $state(!skipDialogue)
    let orpheusDialougePrompt = $state(false)
    let skipNextTime = $state(false)
    let landingPage = $state(!!skipDialogue)
    let rejectResponse = $state(false)
    let errorState = $state(false)

    let typingDone = $state(false);
    let rejectTypingDone = $state(false);
    let errorTypingDone = $state(false);

    $effect(() => {
        if (!initialActionPrompt && !orpheusDialougePrompt && !landingPage) {
            errorState = true;
        }
    });

    $effect(() => {
        if (!browser) return;
        document.body.style.overflow = landingPage ? '' : 'hidden';
    });

    const segments = [
        { text: "Hey, kid, wait a sec. A little " },
        { text: "raccoon", class: "heidi-text" },
        { text: " told me about this " },
        { text: "underground society", italic: true },
        { text: ". All the people there... they're card dealers at heart. They've got a proposition for ya, if you're willing to listen.\n\nPlay by their rules, get dealt a deck to determine what you build (or draw cards to restrict what you can), and outsmart their game. Use your hand right, and you might just come out a rich person. You in?" },
    ];
</script>

<div class="jpg"></div>
<div class="scanlines"></div>

{#if landingPage}
    <a href="https://hackclub.com" class="orpheus-flag" transition:fade={{ duration: 500 }}><img src={orphflag} alt="Orpheus flag" /></a>
{/if}

<svelte:window onclick={initialActionPrompt ? () => {
    initialActionPrompt = false;
    orpheusDialougePrompt = true;
} : (rejectResponse && rejectTypingDone) ? () => {
    window.location.href = "https://hackclub.com";
} : (errorState && errorTypingDone) ? () => {
    window.location.reload();
} : null} />

<div class="content">
    {#if initialActionPrompt}
    <div class="initial-container">
        <div> <!-- don't even ask, i don't know -->
            <p>(<span class="orpheus-text">Orpheus</span> grabs your shoulder as you walk by her)</p>
            <i><p>Click to continue...</p></i>
        </div>
    </div>
    {:else if orpheusDialougePrompt && rejectResponse}
    <div out:fade={{ duration: 500 }}>
        <DialougeBox
            name="Orpheus"
            subtitle="do you even know her?"
            text="Alright. Your choice. You can always come back later."
            ondone={() => { rejectTypingDone = true }}
        >
            {#snippet footer(done)}
                <div class="choices" class:visible={done}>
                    <i>Click anywhere to continue...</i>
                </div>
            {/snippet}
        </DialougeBox>
    </div>
    {:else if orpheusDialougePrompt}
    <div out:fade={{ duration: 500 }}>
        <DialougeBox
            name="Orpheus"
            subtitle="do you even know her?"
            {segments}
            ondone={() => { typingDone = true }}
        >
            {#snippet footer(done)}
                <div class="skip-hint" class:hidden={done}>
                    <i>Click to skip...</i>
                </div>
                <label class="skip-checkbox" class:visible={done}>
                    <input type="checkbox" bind:checked={skipNextTime}> Don't show this dialogue next time
                </label>
                <div class="choices" class:visible={done}>
                    <button type="button" disabled={!done} onclick={() => { if (skipNextTime) document.cookie = "skipDialogue=true; max-age=31536000"; orpheusDialougePrompt = false; landingPage = true; }}>&gt; Tell me more...</button>
                    <button type="button" disabled={!done} onclick={() => { rejectResponse = true }}>&gt; No way. Get me out of here.</button>
                </div>
            {/snippet}
        </DialougeBox>
    </div>
    {:else if landingPage}
    <div class="landing" in:fade={{ duration: 500 }}>
        <div class="landing-header">
            <div class="logo-row">
                <img src={logo} alt="Logo" class="landing-logo">
                <h1>Full House</h1>
            </div>
            <h2>YS: A project based on the hand you are dealt <br> WS: Prizes based on the cards you draw</h2>
            <p class="landing-subtitle">A Hack Club (concept) YSWS</p>
            <div class="landing-buttons">
                <button type="button" onclick={() => { window.location.href = "https://niko.fillout.com/full-house-rsvp" }}>&gt; RSVP</button>
                <button type="button" disabled>&gt; Get started</button>
            </div>
        </div>
        <div class="body-row">
            <div class="body-left">
                <DialougeBox
                    name="smol Orpheus"
                    subtitle="she seems helpful enough..."
                    text="Step 1: Draw five theme cards, pick three that you like. These three will determine what you can and cannot build."
                    instant
                    compact
                />
            </div>
            <div class="body-right">
                <div class="hand" style="--total: 5">
                    <div class="card" style="--i: 0"></div>
                    <div class="card" style="--i: 1"></div>
                    <div class="card" style="--i: 2"></div>
                    <div class="card" style="--i: 3"></div>
                    <div class="card" style="--i: 4"></div>
                </div>
            </div>
        </div>
        <div class="body-row">
            <div class="body-left" style="justify-content: center;">
                <div class="hand" style="--total: 9">
                    <div class="card" style="--i: 0"></div>
                    <div class="card" style="--i: 1"></div>
                    <div class="card" style="--i: 2"></div>
                    <div class="card" style="--i: 3"></div>
                    <div class="card" style="--i: 4"></div>
                    <div class="card" style="--i: 5"></div>
                    <div class="card" style="--i: 6"></div>
                    <div class="card" style="--i: 7"></div>
                    <div class="card" style="--i: 8"></div>
                </div>
            </div>
            <div class="body-right">
                <DialougeBox
                    name="smol Orpheus"
                    subtitle="okay the card count is getting ridiculous"
                    text="Step 2: go and build. With your hours, you will eventually earn the chance to draw more cards. These can vary from extra challenges to reward cards, which you'll cash out at the end of your 'run' to earn rrewards."
                    instant
                    compact
                />
            </div>
        </div>
        <div class="body-row">
            <div class="body-left">
                <DialougeBox
                    name="smol Orpheus"
                    subtitle="profit???"
                    text="Step 3: once all of your projects are shipped, cash out on those reward cards. Then, if you played your cards right, you will walk out a very rich person, and hopefully with some cool projects."
                    instant
                    compact
                />
            </div>
            <div class="body-right">
                <img class="reward-img" src={items} alt="Three white items, their identities unknown" />
            </div>
        </div>
        <DialougeBox
            name="Orpheus"
            subtitle="go get em!"
            segments={[
                { text: "What are you waiting for? RSVP, and maybe the "},
                { text: "ringleader", class: "heidi-text" },
                { text: " will let you into her shop." }
            ]}
            instant
            compact
        />
        <div class="faq">
            <h2>FAQ</h2>
            <p><strong>Q: </strong>Do I need to track my time?<br><strong>A: </strong>Yes, you must track your time via either <a href="https://hackatime.hackclub.com">Hackatime</a> or <a href="https://lapse.hackclub.com">Lapse</a></p>
            <p><strong>Q: </strong>What <i>can</i> I get from this?<br><strong>A: </strong>You'll see closer to launch, but it's too early to say now. We have a few ideas though!</p>
            <p><strong>Q: </strong>If I don't like my theme cards, can I reroll?<br><strong>A: </strong>Yes, but a limited number of times, so try not to get too greedy...</p>
            <p><strong>Q: </strong>Am I eligible to participate?<br><strong>A: </strong>If you are between the ages of 13-18 inclusive, then you are able to participate!</p>
            <p><strong>Q: </strong>How are you able to do this?<br><strong>A: </strong>Full House is supported by <a href="https://hackclub.com">Hack Club</a>, a 501(c)3 nonprofit dedicated to helping teens ship projects.</p>
            <p><strong>Q: </strong>Has this started yet?<br><strong>A: </strong>No, but the website will indicate if it has!</p>
            <p><strong>Q: </strong>I have a question that's not on here!<br><strong>A: </strong>You can always ask @niko or in #full-house, both of which are on the <a href="https://hackclub.com/slack">Hack Club Slack!</a></p>
        </div>
        <footer class="landing-footer">
            <p>Made with &lt;3 by Niko :D</p>
            <p>Open Sourced on <a href="https://github.com/thesleepyniko/full-house">GitHub</a></p>
        </footer>
    </div>
    {:else}
    <DialougeBox
        name="Orpheus"
        subtitle="she seems confused..."
        segments={[
            { text: "You aren't supposed to be here, which means something went wrong...\n(" },
            { text: "Orpheus", class: "orpheus-text" },
            { text: " doesn't know why either, don't ask her)" },
        ]}
        ondone={() => { errorTypingDone = true }}
    >
        {#snippet footer(done)}
            <div class="choices" class:visible={done}>
                <i>Click to reload.</i>
            </div>
        {/snippet}
    </DialougeBox>
    {/if}
</div>

<style>

    .orpheus-text {
        color: #AA706F;
    }

    .orpheus-flag {
        position: fixed;
        bottom: 0;
        left: 0;
        z-index: 3;
    }

    .orpheus-flag img {
        height: 5rem;
        width: auto;
    }

    .reward-img {
        height: 35vmin;
        object-fit: cover;
    }

    .landing {
        color: white;
        padding: 3rem 0 2rem;
        display: flex;
        flex-direction: column;
        gap: 0;
    }

    .landing-header {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 0 2rem 2rem;
    }

    .body-row {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 2rem;
        padding: 2rem;
        max-width: min(1400px, 90vw);
        width: 100%;
        margin: 0 auto;
        box-sizing: border-box;
    }

    .faq {
        max-width: min(1400px, 90vw);
        width: 100%;
        margin: 0 auto;
        padding: 2rem;
        box-sizing: border-box;
        text-align: center;
    }

    .body-left {
        display: flex;
        align-items: center;
    }

    .body-right {
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .landing-footer {
        text-align: center;
        margin-top: 4rem;
        padding: 0 0rem 0rem;
        opacity: 0.4;
        font-size: 0.85rem;
    }

    .logo-row {
        display: flex;
        align-items: center;
        gap: 1.5rem;
    }

    .landing-logo {
        height: 9rem;
        width: auto;
    }

    .logo-row h1 {
        margin: 0;
        font-size: 6rem;
    }

    .landing-subtitle {
        margin: 1rem 0 0;
        font-size: 1.3rem;
        opacity: 0.7;
    }

    .landing-buttons {
        display: flex;
        gap: 2rem;
        margin-top: 1.5rem;
    }
    .landing-buttons button {
        background: none;
        border: none;
        color: white;
        font: inherit;
        font-size: 1.5rem;
        padding: 0;
        cursor: pointer;
    }
    .landing-buttons button:hover:not(:disabled) {
        text-decoration: underline;
    }
    .landing-buttons button:disabled {
        opacity: 0.4;
        cursor: not-allowed;
    }

    .skip-hint {
        text-align: right;
        font-size: 0.8rem;
        opacity: 0.5;
        transition: opacity 0.5s ease;
    }
    .skip-hint.hidden {
        opacity: 0;
    }

    .skip-checkbox {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        gap: 0.5rem;
        font-size: 0.8rem;
        opacity: 0;
        transition: opacity 0.5s ease;
        cursor: pointer;
        margin-top: 0.5rem;
    }
    .skip-checkbox.visible {
        opacity: 0.6;
    }
    .skip-checkbox:hover {
        text-decoration: underline;
    }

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
    .choices button {
        background: none;
        border: none;
        color: inherit;
        font: inherit;
        padding: 0;
        cursor: pointer;
    }
    .choices button:hover {
        font-weight: bold;
        text-decoration: underline;
    }

    .initial-container {
        display: grid;
        place-items: center;
        height: 100vh;
        line-height: 1.1;
        text-align: center;
        color: white;
        font-size: 1.6em;
    }

    a {
        color: white;
        text-decoration: underline;
    }

    /*
    * Fanning Cards
    * Original: Copyright (c) 2026 by Brett Schwickerath
    * (https://codepen.io/schwiiiii/pen/GgJPQvr)
    *
    * Permission is hereby granted, free of charge, to any person
    * obtaining a copy of this software and associated documentation
    * files (the "Software"), to deal in the Software without
    * restriction, including without limitation the rights to use, copy,
    * modify, merge, publish, distribute, sublicense, and/or sell copies
    * of the Software, and to permit persons to whom the Software is
    * furnished to do so, subject to the following conditions:
    *
    * The above copyright notice and this permission notice shall be
    * included in all copies or substantial portions of the Software.
    *
    * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
    * EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
    * MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
    * NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
    * HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
    * WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
    * DEALINGS IN THE SOFTWARE.
    */

    /*
     * CSS Scanlines
     * Original: Copyright (c) 2016 by meduzen
     * (https://codepen.io/meduzen/pen/zxbwRV)
     * Fork: Copyright (c) 2026 by ynef
     * (https://codepen.io/ynef/pen/yvvyGv)
     *
     * Permission is hereby granted, free of charge, to any person
     * obtaining a copy of this software and associated documentation
     * files (the "Software"), to deal in the Software without
     * restriction, including without limitation the rights to use, copy,
     * modify, merge, publish, distribute, sublicense, and/or sell copies
     * of the Software, and to permit persons to whom the Software is
     * furnished to do so, subject to the following conditions:
     *
     * The above copyright notice and this permission notice shall be
     * included in all copies or substantial portions of the Software.
     *
     * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
     * EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
     * MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
     * NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
     * HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
     * WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
     * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
     * DEALINGS IN THE SOFTWARE.
     */

    /* BEGIN FANNING CARDS */
    .hand {
        display: inline-grid;
        counter-set: card 0;
        grid-auto-flow: column;
        grid-auto-columns: 0px;
        gap: 0;
        padding-bottom: 5vmin;
    }

    .card {
        position: relative;
        height: 20vmin;
        counter-increment: card;
    }

    .card:before {
        top: 0;
        left: 50%;
        width: 16vmin;
        height: 19vmin;
        transform-origin: 50% 100%;
        transform: translateX(-50%) rotate(calc((var(--i) - (var(--total) - 1) / 2) * 15deg));
        position: absolute;
        content: counter(card);
        border-radius: 1vmin;
        border: 1px solid currentColor;
        padding: 0.5vmin;
        background-color: hsl(240deg, 10%, 10%);
        transition: transform 200ms ease-out;
    }

    .card:hover:before {
        transform: translateX(-50%) rotate(calc((var(--i) - (var(--total) - 1) / 2) * 15deg)) translateY(-20%);
    }
    /* END FANNING CARDS */

    /* BEGIN SCANLINES */
    .scanlines {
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

    /* ANIMATE UNIQUE SCANLINE */
    @keyframes scanline {
        0% {
            transform: translate3d(0, 200000%, 0);
        }
    }
    @keyframes scanlines {
        0% {
            background-position: 0 50%;
        }
    }
    .jpg {
        position: fixed;
        inset: 0;
        z-index: 0;
        background: #1b1b1b url("https://upload.wikimedia.org/wikipedia/commons/thumb/a/aa/Philips_PM5544.svg/800px-Philips_PM5544.svg.png")
            no-repeat;
        background-size: cover;
    }
    .scanlines {
        position: fixed;
        inset: 0;
        z-index: 1;
        pointer-events: none;
    }
    .content {
        position: relative;
        z-index: 2;
    }
    /* END SCANLINES */
    @media (prefers-reduced-motion: reduce) {
        .scanlines:before,
        .scanlines:after {
            animation: none;
            opacity: 0.2;
        }
    }
    
    :global(html, body) {
        margin: 0;
        padding: 0;
        scrollbar-width: none;
    }

    :global(html::-webkit-scrollbar, body::-webkit-scrollbar) {
        display: none;
    }

    :global(body) {
        font-family: 'JetBrains Mono', monospace;
        min-height: 100vh;
        overflow-x: hidden;
    }
    
</style>