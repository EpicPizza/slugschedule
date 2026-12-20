<script lang="ts">
    import type { Instructor } from "../../../DB/DB";
    import DonutChart from "../../../assets/DonutChart.svelte";
    import { rmpScoreColor } from "../../../ListPanel/ClassItem/ClassItem.svelte";
    import Review from "../Review/Review.svelte";

    export let instructor: Instructor;

    $: relatedReviews = instructor.reviews?.filter(r => r.related) ?? [];
    $: otherReviews = instructor.reviews?.filter(r => !r.related) ?? [];
</script>

<div id="instructor">
    <header>
        <div class="name">
            <h3>Instructor</h3>
            <h1>{instructor.name.replace(",", ", ") || "Unknown"}</h1>
            <span>
                {#if typeof instructor.numRatings !== "number"}
                    RateMyProfessors score not available
                {:else}
                    {instructor.numRatings} ratings
                {/if}
            </span>
        </div>
        {#if instructor.id && instructor.id !== "-1"}
            <div class="donuts">
                <DonutChart
                    color={rmpScoreColor(instructor.avgRating)}
                    number={instructor.avgRating}
                    of={5}
                    label="QUALITY"
                />
                <DonutChart
                    color="white"
                    number={instructor.avgDifficulty}
                    of={5}
                    label="DIFFICULTY"
                />
                <DonutChart
                    color={rmpScoreColor(instructor.wouldTakeAgainPercent / 20)}
                    number={instructor.wouldTakeAgainPercent}
                    of={100}
                    type="percent"
                    label="WOULD TAKE AGAIN"
                />
            </div>
        {/if}
    </header>
    <div>
        {#if instructor.reviews && instructor.reviews.length > 0}
            {#each relatedReviews as review}
                <Review {review} />
            {/each}
            {#if otherReviews.length}
                {#if relatedReviews.length}
                    <h3>Other reviews</h3>
                {/if}
                {#each otherReviews as review}
                    <Review {review} />
                {/each}
            {/if}
            <a href="https://www.ratemyprofessors.com/professor/{instructor.id}" target="_blank" rel="noopener noreferrer">
                See more on RateMyProfessors
            </a>
        {/if}
    </div>
</div>

<style lang="postcss">
    #instructor {
        background-color: var(--gray-700);
        border-radius: 16px 16px 0px 0px;
        padding: 15px;
        margin: -15px;
        margin-top: 25px;

        @media screen and (max-width: 1000px) {
            padding: 10px;
            margin: -10px;
            margin-top: 25px;
            padding-bottom: 100px;
            margin-bottom: -162px !important;
        }

        header {
            display: flex;
            flex-direction: row;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 16px;
            margin-bottom: 25px;
            margin-top: 5px;
            padding: 0px 7.5px 0px 7.5px;

            @media screen and (max-width: 1250px) {
                flex-direction: column;
            }

            .name {
                @media screen and (max-width: 1250px) {
                    text-align: center !important;
                    margin-bottom: 10px;
                }

                h1 {
                    margin: 0;
                    margin-bottom: 5px;
                    font-size: 2em;
                }

                h3 {
                    @media screen and (max-width: 1250px) {
                        margin: 0;
                    }
                }
            }

            .donuts {
                display: flex;
                flex-direction: row;
                flex-wrap: wrap;
                justify-content: flex-end;
                margin-left: auto;
                gap: 8px;

                @media screen and (max-width: 1250px) {
                    margin-left: 0;
                    justify-content: center;
                }
            }
        }

        h3 {
            margin-top: 0px;
            margin-bottom: 5px;
        }

        a {
            width: 100%;
            background-color: #111;
            padding: 10px;
            border-radius: 10px;
            color: white;
            transition: background-color 0.2s ease-in-out;

            &:hover {
                background-color: #222;
            }
        }
    }
</style>
