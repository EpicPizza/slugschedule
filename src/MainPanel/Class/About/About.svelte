<script lang="ts">
    import PinOutline from "svelte-material-icons/PinOutline.svelte";
    import HandCoin from "svelte-material-icons/HandCoin.svelte";
    import ClipboardCheck from "svelte-material-icons/ClipboardCheck.svelte";
    import School from "svelte-material-icons/School.svelte";
    import ClipboardAccountOutline from "svelte-material-icons/ClipboardAccountOutline.svelte";

    import type { Class } from "../../../DB/DB";
    import RichText from "../../../assets/RichText.svelte";
    import SectionTitle from "../SectionTitle.svelte";

    export let item: Class;
</script>

<SectionTitle title="About">
    <PinOutline />
</SectionTitle>
<div class="section top quickAbout">
    <div class="aboutFact">
        <HandCoin />
        {item.details.credits} credits
    </div>
    {#if item.details.generalEducation[0]}
        <div class="aboutFact" title="Fulfills GE requirements">
            <ClipboardCheck />
            {item.details.generalEducation.join(" ")}
        </div>
    {/if}
    <div class="aboutFact">
        <School />
        {item.details.undergraduate ? "Undergraduate" : "Graduate"}
    </div>
    {#if item.details.grading != "Student Option"}
        <div class="aboutFact">
            <ClipboardAccountOutline />
            {item.details.grading}
        </div>
    {/if}
</div>
<div class="section bottom">
    <RichText class="description" content={item.description} />
</div>

<style lang="postcss">
    .section {
        background-color: #0000002d;
        padding: 16px 20px 16px 20px;
        border-radius: 8px;

        &.top {
            border-bottom-right-radius: 4px;
            border-bottom-left-radius: 4px;
        }

        &.bottom {
            border-top-left-radius: 4px;
            border-top-right-radius: 4px;
            border-bottom-right-radius: 8px !important;
            border-bottom-left-radius: 8px !important;
        }

        &.quickAbout {
            margin-bottom: 3px;
            padding-top: 18px;
            padding-bottom: 18px;
            display: flex;
            flex-wrap: wrap;
            gap: 20px;

            .aboutFact {
                flex-direction: row;
                align-items: center;
                gap: 4px;
                display: flex;
            }
        }
    }

    :global(.aboutFact svg) {
        font-size: 24px;
    }
</style>
