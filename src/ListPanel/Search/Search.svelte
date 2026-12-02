<script lang="ts">
    import Fuse from 'fuse.js'
    import { db, focusedClass, searchFilters, listMode } from '../../mainStore';
    import ArrowLeft from "svelte-material-icons/ArrowLeft.svelte";
    import Close from "svelte-material-icons/Close.svelte";
    import Magnify from "svelte-material-icons/Magnify.svelte";
    import Account from "svelte-material-icons/Account.svelte";
    import FilterMultipleOutline from "svelte-material-icons/FilterMultipleOutline.svelte";
    import FilterMultiple from "svelte-material-icons/FilterMultiple.svelte";
    import ClassStatusIcon from '../../assets/ClassStatusIcon.svelte';
    import DateChecker from '../../assets/DateChecker.svelte';
    import Restart from "svelte-material-icons/Restart.svelte";
    import DayChip from '../../Chips/DayChip.svelte';
    import DepartmentChip from '../../Chips/DepartmentChip.svelte';
    import GraduateChip from '../../Chips/GraduateChip.svelte';
    import OnlineChip from '../../Chips/OnlineChip.svelte';
    import SortChip from '../../Chips/SortChip.svelte';
    import StatusChip from '../../Chips/StatusChip.svelte';
    import TimeChip from '../../Chips/TimeChip.svelte';
    import GEChip from '../../Chips/GEChip.svelte';

    let searchElem;
    let searchOuterElem;
    let focused = false;
    export let onSearchClicked = (item) => {};

    $: fuse = new Fuse($db.classes, {
        keys: ['name', 'code', 'number', 'description', 'details.instructionMode', 'instructor.name'],
        threshold: 0.3
    });

    let focus = (e) => { focused = true; tags = false; e.stopPropagation(); }
    let unfocus = (e) => { focused = false; searchElem.value = ""; results = null; e.stopPropagation(); }
    let tags = false;

    let results = null;
    let timeout = null;
    function search(e) {
        if (timeout) clearTimeout(timeout);
        if (e.key == "Enter") {
            focused = false;
            $searchFilters[$listMode].searchResults = e.target.value !== "" ?
                {query: e.target.value, results: fuse.search(e.target.value)} :
                null;
            return;
        }
        timeout = setTimeout(() => {
            results = e.target.value !== "" ? fuse.search(e.target.value) : null;
        }, 500);
    }

    $: {
        if (searchElem && searchElem.value === "") results = null;
    }
    $: {
        if ($searchFilters[$listMode].searchResults === null) {
            results = null;
            if (searchElem) searchElem.value = "";
        } else {
            results = $searchFilters[$listMode].searchResults.results;
            if (searchElem) searchElem.value = $searchFilters[$listMode].searchResults.query;
        }
    }

    $: filtered = Object.values($listMode === "smart" ? {} : $searchFilters[$listMode]).some((v) => v instanceof Array ? v.length : v !== null);

    function resetFilters() {
        $searchFilters[$listMode].department = [];
        $searchFilters[$listMode].instructionMode = [];
        $searchFilters[$listMode].status = [];
        $searchFilters[$listMode].ges = [];
        $searchFilters[$listMode].undergraduate = null;
        $searchFilters[$listMode].days = [];
        $searchFilters[$listMode].startTime = null;
        $searchFilters[$listMode].endTime = null;
        $searchFilters[$listMode].searchResults = null;
        $searchFilters[$listMode].sortMode = null;
    }

    $: filteredCount = Object.keys($searchFilters[$listMode]).reduce((count, key) => {
        if (key === "searchResults" || key === "sortMode") return count;
        
        return count + ($searchFilters[$listMode][key] instanceof Array ? 
            $searchFilters[$listMode][key].length : 
            ($searchFilters[$listMode][key] !== null ? 1 : 0));
    }, 0);

    function focusClass(item, e) {
        focused = false;
        onSearchClicked(item);
        $focusedClass = item;
        e.stopPropagation();
    }

    function handleOutsideInteraction(e: Event) {
        if (searchOuterElem && e.composedPath().includes(searchOuterElem)) return;
        focused = false;
    }

    $: if (focused) {
        searchElem.focus();
    }
</script>

<div class="spacer">
    <div class="searchOuter" class:focused={focused} bind:this={searchOuterElem}>
        <div class="search" on:click={focus} on:focus={focus} on:keypress={focus} aria-label="Search classes" role="searchbox" tabindex="0">
            {#if focused}
                <button on:click={unfocus} on:keypress={unfocus}>
                    <ArrowLeft size="1.5em" />
                </button>
            {:else}
                <Magnify size="1.5em" />
            {/if}
            <input type="text" placeholder={$listMode === "all" ? "Search classes" : "Search starred classes"} on:keyup={search} bind:this={searchElem} />
            {#if searchElem?.value}
                <button on:click={(e) => {$searchFilters[$listMode].searchResults = null; unfocus(e)}} on:keypress={(e) => {$searchFilters[$listMode].searchResults = null; unfocus(e)}} >
                    <Close size="1.5em" />
                </button>
            {/if}
            {#if filteredCount > 0}
                <button class="filtered" on:click={(e) => { if(!focused || !tags) { focused = true; tags = true; } else { unfocus(e); } e.stopPropagation()}} on:keypress={(e) => {focused = true; tags = true; e.stopPropagation()}}>
                    {filteredCount}    
                    <FilterMultiple size="1.5em" />
                </button>
            {:else}
                <button class="filter" on:click={(e) => { if(!focused || !tags) { focused = true; tags = true; } else { unfocus(e); } e.stopPropagation()}} on:keypress={(e) => {focused = true; tags = true; e.stopPropagation()}}>
                    <FilterMultipleOutline size="1.5em" />
                </button>
            {/if}
        </div>
        {#if tags && focused}
            <div class="chipShelf">
                <DepartmentChip />
                <OnlineChip />
                <StatusChip />
                <GEChip />
                <GraduateChip />
                <DayChip />
                <TimeChip />
                <SortChip />
                {#if filtered}
                    <button class="chip" on:click={resetFilters}><Restart size="1.5em" /></button>
                {/if}
            </div>
        {:else if results !== null && focused}
            <div class="results">
                {#each results as result}
                <div class="resultItem" role="link" tabindex="0" on:click={focusClass.bind(null, result.item)} on:keypress={focusClass.bind(null, result.item)}>
                    <ClassStatusIcon status={result.item.availability.status} />
                    <div class="text">
                        <span class="resultCode">
                            {result.item.code}

                            {#if searchElem?.value && result.item.instructor.name.toLowerCase().includes(searchElem?.value.toLowerCase())}
                            <Account size="1.2em" /> {result.item.instructor.name}
                            {/if}
                            {#if searchElem?.value && result.item.number.toString().includes(searchElem?.value)}
                            <span style="color: #888">#{result.item.number}</span>
                            {/if}
                        </span>
                        <h2>{result.item.name}</h2>
                        <DateChecker lightMode background={false} onlyShowConflict={true} number={result.item.number} meetingInfos={result.item.meetingInfos} />
                    </div>
                </div>
                {/each}
            </div>
        {:else}
            <!-- results splash -->
            <p>Search by name ("Biology"), class ID ("CHEM 1A"), description...</p>
        {/if}
    </div>
</div>

<svelte:body on:click|capture={handleOutsideInteraction} on:keypress|capture={handleOutsideInteraction} />

<style>
    .spacer {
        width: 100%;
        height: 75px;
        position: relative;
    }
    .searchOuter {
        position: absolute;
        left: 0;
        top: 0;
        overflow: hidden;
        box-sizing: border-box;
        height: 54px;
        width: calc(100% - 20px);
        margin: 10px;
        border-radius: 27px;
        transition: border-radius 0.2s ease-in-out, margin 0.1s ease-in-out, padding 0.1s ease-in-out, height 0.2s ease-in-out, width 0.1s ease-in-out;
    }
    .searchOuter p {
        color: black;
    }
    .search {
        color: black;
        background-color: #eee;
        margin: auto;
        border-radius: 27px;
        padding: 15px 20px;
        user-select: none;
        cursor: text;

        display: flex;
        flex-direction: row;
        align-items: center;
        border-bottom-color: transparent;
        transition: border-bottom-color 0.2s ease-in-out;
    }
    .search:focus-visible {
        border-color: black;
        border-style: solid;
        border-width: 5px;
    }
    .results {
        overflow: auto;
        height: calc(100% - 50px);
    }
    .resultItem {
        height: 80px;
        color: black;
        border-bottom: 1px solid #ccc;
        cursor: pointer;
        user-select: none;

        display: flex;
        flex-direction: row;
        align-items: center;
        gap: 10px;
    }
    .resultItem .resultCode {
        display: flex;
        gap: 2px;
        align-items: center;
    }
    :global(.resultItem .resultCode svg) {
        margin-left: 5px;
    }
    .resultItem h2 {
        margin: 0;
        line-height: 1em;
        font-size: 1.2em;
    }
    .search input {
        font-size: 18px;
        font-family: unset;
        background-color: unset;
        color: black;
        border: none;
        outline: none;
        padding: 0;
        flex: 1;
        min-width: 0;
        margin-left: 10px;
    }
    .search button {
        background-color: transparent;
        border: none;
        padding: 0;
        color: unset;
        line-height: 0;
        flex-shrink: 0;
    }
    .search button:focus:not(:focus-visible) {
        outline: none;
    }

    .searchOuter.focused {
        z-index: 20;
        background-color: #eee;
        height: 50dvh;
        width: 100%;
        padding: 10px;
        margin: 0px;
        border-radius: 27px;
        max-height: calc(100dvh - 20px);
    }
    .results::-webkit-scrollbar {
        width: 5px;
    }
    .results::-webkit-scrollbar-track {
        background-color: transparent;
    }
    .results::-webkit-scrollbar-thumb {
        background-color: #ccc;
    }
    .searchOuter.focused .search {
        border-radius: 0px;
        border-bottom: 1px solid #999;
    }
    .chipShelf {
        display: flex;
        flex-direction: row;
        gap: 7px;
        padding: 0 0 10px 10px;
        flex-wrap: wrap;
        margin-top: 15px;
    }
    .filtered {
        background-color: var(--gray-900) !important;
        color: white !important;
        border-radius: 100px;
        padding: 5px 10px 5px 12.5px !important;
        margin: -5px -10px -5px 5px !important;
        display: flex;
        align-items: center;
        gap: 3px;
        font-weight: bold;
    }
    .filter {
        margin: -10px !important; 
        padding: 10px !important;
        margin-left: 0px !important;
    }
    @media screen and (max-width: 1000px) {
        .searchOuter.focused {
            height: calc(100vh - 70px);
            border-radius: 27px 27px 0 0;
        }
    }
</style>