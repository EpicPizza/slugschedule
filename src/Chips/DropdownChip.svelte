<script lang="ts">
    import MenuDown from "svelte-material-icons/MenuDown.svelte";
    import Check from "svelte-material-icons/Check.svelte";
    import Close from "svelte-material-icons/Close.svelte";
    import { tick } from "svelte";
    import { fly } from "svelte/transition";

    export let options = {};
    export let label = "Label";
    export let multiple = false;
    export let minWidth: string|null = null;
    export let displayValue = null;
    export let onChange = (value: string[]) => {};

    function selectOption(option) {
        if (multiple) {
            if (value.includes(option)) {
                value = value.filter(v => v !== option);
            } else {
                value = [...value, option];
            }
        } else {
            if (value.includes(option)) {
                value = [];
            } else {
                value = [option];
            }
            open = false;
        }
        onChange(value);
    }

    let chipElem;
    let height = 0;
    let top = 0;
    let left = 0;

    function updateMenuPosition() {
        if (!chipElem) return;
        const bounds = chipElem.getBoundingClientRect();
        top = bounds.bottom + 2;
        height = Math.max(120, Math.min(500, window.innerHeight - top - 10));

        if (window.innerWidth <= 1000) {
            left = 0;
        } else {
            const menuWidth = 300;
            const containerBounds = chipElem.closest(".searchOuter")?.getBoundingClientRect();
            const minLeft = containerBounds ? containerBounds.left + 10 : 10;
            const maxRight = containerBounds ? containerBounds.right - 10 : window.innerWidth - 10;
            left = Math.max(minLeft, Math.min(bounds.left, maxRight - menuWidth));
        }
    }

    $: if (open) {
        value;
        updateMenuPosition();
        tick().then(updateMenuPosition);
    }

    let open = false;
    export let value = [];

    function toggle(e) {
        if (open) {
            clickOut();
        } else {
            open = true;
        }
    }

    function clickOut(e?) {
        if (e && e.target.closest(`.chip.${label.replaceAll(".", "")}`)) return;
        open = false;
    }

    $: chipLabel = displayValue ?
        displayValue(value, label, options) : label + (value.length != 0 ? (" (" + (value.length === 1 ? value[0] : `${value.length}`) + ")") : "");
</script>

<div class="chipContainer">
    <div
        role="button"
        tabindex="0"
        bind:this={chipElem}
        class="chip {value.length > 0 ? 'main' : ''} {label.replaceAll(".", "")}"
        class:active={value.length}
        style={minWidth ? `min-width: ${minWidth};` : ""}
        on:click={toggle}
        on:keypress={toggle}
    >
        {chipLabel}
        <span class="arrow" style={open ? "transform: rotate(180deg)" : ""}>
            <MenuDown size="1.25rem" />
        </span>
        {#if open}
        <div
            role="listbox"
            tabindex={-1}
            style={`max-height: ${height}px; top: ${top}px; left: ${left}px;`}
            transition:fly={{duration: 100, y: -50}}
            class="options"
            on:click={(e) => e.stopPropagation()}
            on:keypress={(e) => e.stopPropagation()}
        >
            {#each Object.keys(options) as option}
                <div class="option" role="option" tabindex="0" aria-selected={value.includes(option)} class:selected={value.includes(option)} on:click={selectOption.bind(null, option)} on:keypress={selectOption.bind(null, option)}>
                    <Check />
                    {options[option]}
                </div>
            {/each}
        </div>
        {/if}
    </div>
    {#if value.length > 0}
        <div
            role="button"
            tabindex="0"
            class="chip clear"
            class:active={value.length}
            style={minWidth ? `min-width: ${minWidth};` : ""}
            on:click={() => { value = []; onChange(value);}}
            on:keypress={() => {value = []; onChange(value);}}
        >
            <Close size=1.1rem />
        </div>
    {/if}
</div>

<svelte:body on:click={clickOut} />
<svelte:window on:resize={() => { if (open) updateMenuPosition(); }} />

<style>
    .chipContainer {
        display: flex;
        gap: 8px;
    }
    .options {
        position: fixed;
        z-index: 30;
        background-color: #222;
        box-sizing: border-box;
        width: 300px;
        max-height: 500px;
        overflow-y: auto;
        border-radius: 5px;
        box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
        border: 1px solid #777;
        color: white;
    }
    .main {
        margin-right: -5px;
        border-radius: 8px 4px 4px 8px;
    }
    .clear {
        border-radius: 4px 8px 8px 4px;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        width: 30px;
        padding: 0px;
        padding-right: 2px;
    }
    .arrow {
        margin-right: -2px;
    }
    .options::-webkit-scrollbar-thumb {
        background-color: #333;
    }
    .options::-webkit-scrollbar-thumb:hover {
        background-color: #555;
    }
    .options::-webkit-scrollbar-track {
        width: 5px;
        background-color: #222;
    }
    .option {
        text-align: left;
        padding: 10px;
    }
    .option:focus-visible {
        margin: 2px;
        padding: 8px;
    }
    .option:hover {
        background-color: #333;
    }
    :global(.option:not(.selected) svg) {
        opacity: 0;
    }
    .option.selected {
        background-color: #444;
    }
    .chip > span {
        display: inline-block;
        line-height: 0;
    }
    @media screen and (max-width: 1000px) {
        .options {
            width: 100%;
        }
    }
</style>
