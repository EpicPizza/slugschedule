<script lang="ts">
    import MapMarker from "svelte-material-icons/MapMarker.svelte";
    import Monitor from "svelte-material-icons/Monitor.svelte";
    import CalendarRange from "svelte-material-icons/CalendarRange.svelte";
    import OpenInNew from "svelte-material-icons/OpenInNew.svelte";

    import type { Class } from "../../../DB/DB";
    import { db, home } from "../../../mainStore";
    import DateChecker from "../../../assets/DateChecker.svelte";

    export let item: Class;

    let location = item.meetingInfos.length ? item.meetingInfos[0].location : null;
    $: place =
        location &&
        location !== "Online" &&
        location !== "N/A" &&
        location !== "Remote Instruction" &&
        !location.includes("TBD") ?
        encodeURIComponent("Santa Cruz " + location.split(" ").slice(0, -1).join(" ")) :
        null;
</script>

<aside>
    <a
        class="addToCartBtn"
        target="_blank"
        rel="noopener noreferrer"
        style={!place ? "margin-top: 5px" : ""}
        href={"https://pisa.ucsc.edu/cs9/prd/sr9_2013/index.php?action=detail&class_data=" + btoa(`a:2:{s:5:":STRM";s:4:"${$db.term}";s:10:":CLASS_NBR";s:5:"${item.number}";}7`)}
    >
        View in Class Search
        <OpenInNew />
    </a>
    {#if place}
        {#if $home}
            <iframe
                title="Walking Directions"
                style="height:300px;width:100%;border:0;"
                frameborder="0"
                src={`https://www.google.com/maps/embed/v1/directions?origin=${$home.replace(" ", "+")},+Santa+Cruz,+CA,+USA&destination=${place}&mode=walking&key=AIzaSyBFw0Qbyq9zTFTd-tUY6dZWTgaQzuU17R8`}
            />
        {:else}
            <iframe
                title="Location"
                style="height:300px;width:100%;border:0;"
                frameborder="0"
                src={`https://www.google.com/maps/embed/v1/place?q=${place}&key=AIzaSyBFw0Qbyq9zTFTd-tUY6dZWTgaQzuU17R8`}
            />
        {/if}
    {/if}
    {#each item.meetingInfos as meetingInfo}
        <button
            class="fact"
            class:clickable={meetingInfo.location !== "Online" && meetingInfo.location !== "Remote Instruction" && location != meetingInfo.location}
            aria-disabled={meetingInfo.location !== "Online" && meetingInfo.location !== "Remote Instruction" && location != meetingInfo.location}
            on:click={() => meetingInfo.location === "Online" || meetingInfo.location === "Remote Instruction" ? {} : location = meetingInfo.location}
        >
            {#if meetingInfo.location === "Online" || meetingInfo.location === "Remote Instruction"}
                <Monitor /> {item.details.instructionMode}
            {:else}
                <MapMarker /> {meetingInfo.location}
            {/if}
        </button>
    {/each}
    {#if item.meetingInfos.some(x => x.dayAndTime)}
        <DateChecker background compressed={false} number={item.number} meetingInfos={item.meetingInfos} />
    {/if}
    <div class="fact bottom">
        <CalendarRange />
        {[...new Set(item.meetingInfos.map(x => x.dates))].join(", ")}
    </div>
</aside>

<style lang="postcss">
    aside {
        position: sticky;
        top: 0px;
        width: 300px;
        flex-shrink: 0;
        overflow: hidden;
        height: fit-content;

        @media screen and (max-width: 1250px) {
            width: 100%;
        }

        iframe {
            border-radius: 4px;
        }

        a.addToCartBtn {
            width: calc(100% - 20px);
            padding: 10px;
            border-radius: 8px 8px 4px 4px;
            margin-bottom: 3px;
            display: flex;
            gap: 10px;
            align-items: center;
            justify-content: center;
            background-color: var(--gray-900);
            color: white;
            height: 30px;
            transition: background-color 0.2s ease-in-out;

            &:hover {
                background-color: #222;
            }
        }

        .fact {
            display: flex;
            flex-direction: row;
            align-items: center;
            gap: 15px;
            padding: 10px;
            background-color: #0000002d;
            border-radius: 4px;
            margin-bottom: 3px;

            @media screen and (max-width: 1250px) {
                display: inline-flex;
            }

            &.clickable {
                cursor: pointer;
            }

            &.bottom {
                width: calc(100% - 20px);
                border-top-left-radius: 4px;
                border-top-right-radius: 4px;
                border-bottom-right-radius: 8px !important;
                border-bottom-left-radius: 8px !important;
            }
        }

        button.fact {
            font-weight: unset;
            color: unset;
            border: none;
            background-color: #0000002d;
            border-radius: 4px;
            width: 100%;
            margin-bottom: 3px;

            &:focus:not(:focus-visible) {
                outline: none;
            }
        }
    }

    :global(.fact svg) {
        font-size: 24px;
    }
</style>
