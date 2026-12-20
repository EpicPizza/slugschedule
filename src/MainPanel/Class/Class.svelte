<script lang="ts">
    import ArrowLeft from "svelte-material-icons/ArrowLeft.svelte";
    import Star from "svelte-material-icons/Star.svelte";
    import StarOutline from "svelte-material-icons/StarOutline.svelte";
    import ClipboardEditOutline from "svelte-material-icons/ClipboardEditOutline.svelte";
    import Poll from "svelte-material-icons/Poll.svelte";
    import VectorCombine from "svelte-material-icons/VectorCombine.svelte";
    import AsteriskCircleOutline from "svelte-material-icons/AsteriskCircleOutline.svelte";

    import { onDestroy, onMount } from "svelte";
    import { type Class, ClassStatus } from "../../DB/DB";
    import { db, focusedClass, starredClasses, liveUpdates, detectTerm, shouldAnimate } from "../../mainStore";
    import ClassWidget from "../../assets/ClassWidget.svelte";
    import AssociatedClass from "../../assets/AssociatedClass.svelte";
    import ClassesByCode from "../../assets/ClassesByCode.svelte";
    import RichText from "../../assets/RichText.svelte";

    import Enrollment from "./Enrollment/Enrollment.svelte";
    import GradeDistribution from "./GradeDistribution/GradeDistribution.svelte";
    import Prerequisites from "./Prerequisites/Prerequisites.svelte";
    import SectionTitle from "./SectionTitle.svelte";
    import ClassHeader from "./Header/Header.svelte";
    import About from "./About/About.svelte";
    import Sidebar from "./Sidebar/Sidebar.svelte";
    import Instructor from "./Instructor/Instructor.svelte";

    export let item: Class;

    let lastUpdate = $db?.lastUpdate ? new Date($db.lastUpdate) : new Date();
    async function updateClass() {
        const endpoint = `https://my.ucsc.edu/PSIGW/RESTListeningConnector/PSFT_CSPRD/SCX_CLASS_DETAIL.v1/${$db.term}/${item.number}`;
        const res = await fetch(endpoint);
        if (res.ok) {
            const data = await res.json();
            // Assign new data to item
            item.name = data.primary_section.title_long;
            item.description = data.primary_section.description;
            if (data.notes) {
                item.classNotes = data.notes.join("\n\n");
            }
            item.enrollmentRequirements = data.primary_section.requirements;
            // If combined section, primary_section will have the wrong numbers, so
            // find the correct section from combined_sections
            const enrollmentSection = "combined_sections" in data
                ? data.combined_sections.find(x => x.class_nbr === item.number.toString())
                : data.primary_section;
            const status = enrollmentSection.enrl_status === "Open" ? ClassStatus.Open :
                enrollmentSection.enrl_status === "Wait List" ? ClassStatus.Waitlist :
                ClassStatus.Closed;
            item.availability = {
                status,
                capacity: parseInt(enrollmentSection.capacity),
                enrolled: parseInt(enrollmentSection.enrl_total),
                waitlist: parseInt(enrollmentSection.waitlist_total),
                waitlistCapacity: parseInt(enrollmentSection.waitlist_capacity)
            };
            if (data.secondary_sections) {
                for (let secondarySection of data.secondary_sections) {
                    const index = item.associatedClasses.findIndex(x => x.number === parseInt(secondarySection.class_nbr));
                    if (index !== -1) {
                        const sectionStatus = secondarySection.enrl_status === "Open" ? ClassStatus.Open :
                            secondarySection.enrl_status === "Wait List" ? ClassStatus.Waitlist :
                            ClassStatus.Closed;
                        item.associatedClasses[index].availability = {
                            status: sectionStatus,
                            capacity: parseInt(secondarySection.capacity),
                            enrolled: parseInt(secondarySection.enrl_total),
                            waitlist: parseInt(secondarySection.waitlist_total),
                            waitlistCapacity: parseInt(secondarySection.waitlist_capacity)
                        };
                    }
                }
            }
            item = item;
            lastUpdate = new Date();
            console.log("Class data updated");
        } else {
            console.error("Failed to update class data");
        }
    }

    let updateInterval: ReturnType<typeof setInterval>;
    onMount(() => {
        if (!$liveUpdates || $db.term !== detectTerm()) return;
        updateClass();
        updateInterval = setInterval(updateClass, 60 * 1000); // every minute
        $shouldAnimate = false;
    });
    onDestroy(() => {
        clearInterval(updateInterval);
    });

    function toggleStar(e: MouseEvent) {
        e.stopPropagation();
        if ($starredClasses.includes(item.number)) {
            $starredClasses = $starredClasses.filter(x => x !== item.number);
        } else {
            $starredClasses = [...$starredClasses, item.number];
        }
    }

    let enrolledInLastDay = 0;
</script>

<div class="class">
    <div class="classInfo">
        <ClassHeader
            {item}
            {lastUpdate}
            {enrolledInLastDay}
            onToggleStar={toggleStar}
        />

        <About {item} />
        <ClassesByCode code={item.code} number={item.number} />

        {#if item.combinedSections.length}
            <SectionTitle title="Combined sections with">
                <VectorCombine />
            </SectionTitle>
            <div class="combinedSections">
                {#each item.combinedSections.filter(x => x !== item.number) as combinedSection}
                    {#key combinedSection}
                        <ClassWidget number={combinedSection} />
                    {/key}
                {/each}
            </div>
        {/if}

        {#if item.enrollmentRequirements}
            <SectionTitle title="Prerequisites">
                <AsteriskCircleOutline></AsteriskCircleOutline>
            </SectionTitle>
            <div class="section">
                <RichText class="notes" content={item.enrollmentRequirements} />
            </div>
        {/if}

        {#if item.classNotes}
            <SectionTitle title="Notes">
                <ClipboardEditOutline />
            </SectionTitle>
            <div class="section">
                <RichText class="notes" content={item.classNotes} />
            </div>
        {/if}

        {#if item.associatedClasses.length}
            <SectionTitle title="Associated Classes">
                <VectorCombine />
            </SectionTitle>
            <div class="associatedClasses">
                {#each item.associatedClasses as associatedClass}
                    <AssociatedClass item={associatedClass} />
                {/each}
            </div>
        {/if}

        <Enrollment bind:enrolledInLastDay number={item.number} availability={item.availability} {lastUpdate} />

        {#if item.gradeDistributions.length}
            <SectionTitle title="Grade Distribution">
                <Poll />
            </SectionTitle>
            <GradeDistribution {item} />
        {/if}
    </div>
    <div class="divider"></div>
    <Sidebar {item} />
</div>

<Instructor instructor={item.instructor} />

<header class="mobileHeader">
    <button class="roundBtn" on:click={() => $focusedClass = null}>
        <ArrowLeft />
    </button>
    <h2>{item.code}</h2>
    <button class="roundBtn" title="Star this class for later" on:click={toggleStar}>
        {#if $starredClasses.includes(item.number)}
            <Star />
        {:else}
            <StarOutline />
        {/if}
    </button>
</header>

<style lang="postcss">
    .class {
        display: flex;
        flex-direction: row;
        gap: 7px;
        position: relative;
        align-items: stretch;

        @media screen and (max-width: 1250px) {
            flex-direction: column;
        }

        .classInfo {
            width: 100%;
            overflow: hidden;

            .section {
                background-color: #0000002d;
                padding: 16px 20px 16px 20px;
                border-radius: 8px;
            }

            .combinedSections {
                overflow: hidden;
                border-radius: 8px;
                display: grid;
                grid-template-columns: repeat(2, 1fr);
                align-items: flex-start;
                gap: 3px;

                & > :global(*:last-child:nth-child(odd)) {
                    grid-column: span 2;
                }
            }

            .associatedClasses {
                border-radius: 8px;
                overflow: hidden;
                display: grid;
                grid-template-columns: 1fr 1fr;
                align-items: stretch;
                gap: 3px;

                @media screen and (max-width: 500px) {
                    grid-template-columns: 1fr;
                }
            }
        }

        .divider {
            background-color: var(--gray-500);
            min-width: 2px;
            border-radius: 10px;
            margin: 0px 8px 0px 8px;
        }
    }

    header.mobileHeader {
        h2 {
            margin: 0;
        }
    }
</style>
