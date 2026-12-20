<script lang="ts">
    import School from "svelte-material-icons/School.svelte";
    import Star from "svelte-material-icons/Star.svelte";
    import StarOutline from "svelte-material-icons/StarOutline.svelte";
    import ShareVariant from "svelte-material-icons/ShareVariant.svelte";
    import TrendingUp from "svelte-material-icons/TrendingUp.svelte";
    import TrendingDown from "svelte-material-icons/TrendingDown.svelte";
    import Information from "svelte-material-icons/Information.svelte";

    import { type Class, ClassStatus } from "../../../DB/DB";
    import { db, starredClasses, detectTerm } from "../../../mainStore";
    import { rmpScoreColor } from "../../../ListPanel/ClassItem/ClassItem.svelte";
    import CopyClassNumber from "../../../assets/CopyClassNumber.svelte";
    import ShareModal from "../../../assets/ShareModal.svelte";
    import ClassStatusIcon from "../../../assets/ClassStatusIcon.svelte";
    import RollingNumber from "../../../assets/RollingNumber.svelte";

    export let item: Class;
    export let lastUpdate: Date;
    export let enrolledInLastDay: number;
    export let onToggleStar: (e: MouseEvent) => void;

    function printTerm(termNum: number): string {
        const year = "20" + termNum.toString().slice(1, 3);
        const quarterCode = termNum % 10;
        const quarterMap: { [key: number]: string } = {
            0: "Winter",
            2: "Spring",
            4: "Summer",
            8: "Fall"
        };
        return ` (${quarterMap[quarterCode]} ${year})`;
    }

    let shareOpen = false;
    let sharebutton: HTMLButtonElement;

    function openModal() {
        shareOpen = true;
    }

    function closeModal() {
        shareOpen = false;
        sharebutton?.focus();
    }

    $: openSeatsOnWaitlisted =
        $db.term === detectTerm() &&
        item.availability.status === ClassStatus.Waitlist &&
        item.availability.capacity > item.availability.enrolled;
</script>

<header class="title" style={openSeatsOnWaitlisted ? "border-bottom-left-radius: 4px; border-bottom-right-radius: 4px;" : ""}>
    <div class="actionRow">
        <h2 class="text">
            {item.code}
            {#if $db.term !== detectTerm()}
                <span class="different-term">{printTerm($db.term)}</span>
            {/if}
            <CopyClassNumber number={item.number} />
        </h2>
        <button class="starBtn" title="Star this class for later" on:click={onToggleStar}>
            {#if $starredClasses.includes(item.number)}
                <Star />
            {:else}
                <StarOutline />
            {/if}
        </button>
        <button class="shareBtn" title="Share this class" on:click={openModal} bind:this={sharebutton}>
            <ShareVariant />
        </button>
        {#if shareOpen}
            <ShareModal
                url={`${document.location.origin}${document.location.pathname}?class=${item.number}&term=${$db.term}`}
                classes={[item.number]}
                headerText="Share this class"
                onClose={closeModal}
            />
        {/if}
    </div>
    <div class="text titleRow">
        <h1>
            {item.name}
        </h1>
    </div>
    <div class="infoRow">
        <a href="#enrollment" class="enrollmentRow">
            <ClassStatusIcon status={item.availability.status} />
            <div class="status">
                <div class="spots">
                    {#if item.availability.status === ClassStatus.Closed}
                        Closed
                    {:else if item.availability.capacity <= item.availability.enrolled || item.availability.status === ClassStatus.Waitlist}
                        Full
                    {:else if item.availability.capacity - item.availability.enrolled === 1}
                        One spot remaining!
                    {:else if item.availability.enrolled === 0}
                        All {item.availability.capacity} seats left
                    {:else}
                        <span><RollingNumber number={item.availability.capacity - item.availability.enrolled} /> spots left <span style="font-weight: 300;">out of {item.availability.capacity}</span></span>
                    {/if}

                    {#if item.availability.status === ClassStatus.Waitlist}
                        <span>(<RollingNumber number={item.availability.waitlist} /> on waitlist)</span>
                    {/if}
                </div>
                {#if enrolledInLastDay !== 0}
                    <h2 class="trend">
                        {#if enrolledInLastDay > 0}
                            <TrendingUp size="2em" />
                        {:else}
                            <TrendingDown size="2em" />
                        {/if}
                        <div>
                            <span><RollingNumber number={Math.abs(enrolledInLastDay)} /> {enrolledInLastDay < 0 ? "dropped" : "enrolled"} last day</span>
                            <span>({Math.round(Math.abs(enrolledInLastDay) / item.availability.capacity * 100)}%)</span>
                        </div>
                    </h2>
                {:else}
                    <div class="trend" style="margin: 3px 0px 4px 0px;">Updated {lastUpdate.toLocaleTimeString(navigator.language, {
                        hour: 'numeric',
                        minute: '2-digit'
                    })}</div>
                {/if}
            </div>
        </a>
        <a href={typeof item.instructor.numRatings !== "number" ? "#" : "#instructor"} class="instructorRow">
            <div class="instructorLeft">
                <div class="icon">
                    <School />
                </div>
                <div class="instructor">
                    <div class="name">
                        {item.instructor.name.replace(",", ", ") || "Unknown"}
                    </div>
                    <div class="ratingInfo">
                        {#if typeof item.instructor.numRatings !== "number"}
                            RMP score not available
                        {:else}
                            {item.instructor.numRatings} ratings
                        {/if}
                    </div>
                </div>
            </div>
            {#if item.instructor.id && item.instructor.id !== "-1"}
                {@const avgRating = item.instructor.avgRating}
                {@const avgDifficulty = item.instructor.avgDifficulty}

                <div class="ratings">
                    <div style="background-color: {rmpScoreColor(avgRating)};" class="ratingSection">
                        <div class="ratingLabel">Quality</div>
                        <div class="ratingValue">{avgRating < 10 ? Math.max(avgRating, 0).toFixed(1) : avgRating}</div>
                    </div>
                    <div style="background-color: #aaaaaa;" class="ratingSection">
                        <div class="ratingLabel">Difficulty</div>
                        <div class="ratingValue">{avgDifficulty < 10 ? Math.max(avgDifficulty, 0).toFixed(1) : avgDifficulty}</div>
                    </div>
                </div>
            {/if}
        </a>
    </div>
</header>

{#if openSeatsOnWaitlisted}
    <!-- waitlists can have empty spots even though you can't enroll in them. -->
    <div class="note">
        <Information size="24px" />
        <div style="flex-grow: 1">
            <h2>This class is still full, even though there's {item.availability.capacity - item.availability.enrolled} open {item.availability.capacity - item.availability.enrolled === 1 ? "seat" : "seats"}</h2>
            <p>You can't enroll directly into a waitlisted class, even if it has empty seats. These seats will automatically be filled by the waitlist at <b>9:00 AM</b> each day. Use the waitlist to enroll.</p>
        </div>
    </div>
{/if}

<style lang="postcss">
    header.title {
        display: flex;
        flex-direction: column;
        align-items: stretch;
        gap: 3px;
        background-color: var(--gray-900);
        border-radius: 8px;
        container-type: inline-size;
        container-name: header;

        .actionRow {
            display: flex;
            gap: 3px;
            padding: 3px 3px 0px;

            .text {
                margin: 0;
                padding: 16px 17px 10px 17px;
                font-size: 20px;
                width: 100%;
                line-height: 20px;

                .different-term {
                    color: orange;
                }

                @media screen and (max-width: 500px) {
                    font-size: 1.2em;
                }
            }

            button {
                padding: 4px 10px 4px 10px;
                background-color: var(--gray-700);
                font-size: 24px;
                display: flex;
                align-items: center;
                justify-content: center;
                border: 2px solid var(--gray-600);
                margin: 4px;
                margin-left: 0px;
            }
        }

        .titleRow {
            padding: 3px 20px 5px 20px;

            h1 {
                margin: 0;
                font-size: 2.5em;
                margin-bottom: 5px;

                @media screen and (max-width: 500px) {
                    font-size: 1.8em;
                }
            }
        }

        .infoRow {
            display: flex;
            gap: 10px;
            align-items: stretch;
            position: relative;
            overflow: hidden;
            padding: 12px 20px 12px 20px;

            @container header (width < 700px) {
                flex-direction: column;
                gap: 10px;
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

            .enrollmentRow {
                display: flex;
                align-items: center;
                gap: 16px;
                font-size: 24px;
                background-color: #00000000 !important;
                padding: 0px;

                .status {
                    display: flex;
                    flex-direction: column;
                    gap: 0px;
                }

                .spots {
                    font-size: 18px;
                    font-weight: 700;
                    white-space: nowrap;
                }

                .trend {
                    margin: 0;
                    display: inline-flex;
                    font-size: 14px;
                    align-items: center;
                    font-weight: 300;
                    gap: 3px;
                    white-space: nowrap;
                }
            }

            .instructorRow {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 16px;
                overflow: hidden;
                min-width: 45%;
                margin-left: auto;
                background-color: #00000000 !important;
                padding: 0px;

                @container header (width < 700px) {
                    min-width: 45%;
                    margin-left: 0px;
                }

                .instructorLeft {
                    display: flex;
                    align-items: center;
                    gap: 15px;
                    overflow: hidden;
                }

                .icon {
                    font-size: 30px;
                }

                .instructor {
                    display: flex;
                    flex-direction: column;
                    gap: 3px;
                    padding-right: 2px;
                    overflow: hidden;

                    .name {
                        font-size: 18px;
                        font-weight: 700;
                        white-space: nowrap;
                        text-overflow: ellipsis;
                        overflow: hidden;
                    }

                    .ratingInfo {
                        font-size: 14px;
                        font-weight: 300;
                        padding-bottom: 4px;
                        white-space: nowrap;
                        width: fit-content;
                    }
                }

                .ratings {
                    display: flex;
                    flex-direction: row;
                    gap: 3px;

                    .ratingSection {
                        border-radius: 4px;
                        color: black;
                        padding: 2.5px 8px 2.5px 8px;
                        width: 67px;

                        .ratingLabel {
                            white-space: nowrap;
                            font-size: 12px;
                            font-weight: 700;
                        }

                        .ratingValue {
                            font-size: 24px;
                            font-weight: 900;
                            margin: -6px 0px -4px 0px;
                        }
                    }
                }
            }
        }
    }

    .note {
        display: flex;
        gap: 16px;
        padding: 12px 20px 12px 20px;
        justify-content: center;
        align-items: center;
        background-color: var(--waitlist-dark);
        border-radius: 4px 4px 8px 8px;
        margin-top: 3px;

        h2 {
            margin: 0;
            font-size: 20px;
            line-height: 24px;
            margin-top: 4px;
            margin-bottom: 4px;
        }

        p {
            margin: 0;
            line-height: 24px;
            margin-bottom: 4px;
            white-space: pre-line;
        }
    }
</style>
