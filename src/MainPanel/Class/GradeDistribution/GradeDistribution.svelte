<script context="module" lang="ts">
    const gpas = {
        "A+": 4.0,
        "A": 4.0,
        "A-": 3.7,
        "B+": 3.3,
        "B": 3.0,
        "B-": 2.7,
        "C+": 2.3,
        "C": 2.0,
        "C-": 1.7,
        "D+": 1.3,
        "D": 1.0,
        "D-": 0.7,
        "F": 0.0
    }
    const notGraded = ["P", "NP", "W", "I", "S", "U"];
    export function calculateAverageGPA(gradeDistributions) {
        let total = {
            "A+": 0,
            "A": 0,
            "A-": 0,
            "B+": 0,
            "B": 0,
            "B-": 0,
            "C+": 0,
            "C": 0,
            "C-": 0,
            "D+": 0,
            "D": 0,
            "D-": 0,
            "F": 0,
            "P": 0,
            "NP": 0,
            "W": 0,
            "S": 0,
            "I": 0,
            "U": 0,
        }

        for (let distribution of gradeDistributions) {
            for (let key of Object.keys(total)) {
                total[key] += distribution[key] || 0;
            }
        }

        // remove students who haven't been graded
        let gradedStudents = Object.values(total).reduce((acc, value) => acc + value, 0);
        notGraded.forEach(key => gradedStudents -= total[key]);

        return Object.entries(total).reduce((acc, [key, value]) => {
            return acc + (gpas[key] ?? 0) * value;
        }, 0) / gradedStudents;
    }
    export function calculateDifficulty(averageGPA: number) {
        if (averageGPA >= 3.7) {
            return 'a breeze';
        } else if (averageGPA >= 3.3) {
            return 'easy';
        } else if (averageGPA >= 3.0) {
            return 'fine';
        } else if (averageGPA >= 2.7) {
            return 'hard';
        } else {
            return 'challenging';
        }
    }
</script>
<script lang="ts">
    import { Bar } from 'svelte-chartjs'
    import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from "chart.js"
    import Class from "../Class.svelte";
    import { prettyTerm } from '../../../SidePanel/TopPanel.svelte';

    ChartJS.register(
        Title,
        Tooltip,
        Legend,
        BarElement,
        CategoryScale,
        LinearScale
    );

    const options = {
        color: "white",
        backgroundColor: "#111",
        borderColor: "white",
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
            legend: {
                align: 'start'
            },
            tooltip: {
                mode: 'index',
                intersect: false
            }
        },
        hover: {
            mode: 'index',
            intersect: false
        },
        layout: {
            padding: {
                bottom: 0
            }
        },
        scales: {
            x: {
                color: 'white',
                ticks: {
                    color: '#ccc'
                },
                grid: {
                    color: '#555'
                }
            },
            y: {
                min: 0,
                color: 'white',
                ticks: {
                    color: '#ccc'
                },
                grid: {
                    color: '#555'
                }
            }
        }
    }

    export let item: Class;
    
    function gradeFromGPA(gpa: number) {
        let grades = Object.keys(gpas);
        if (gpa >= 4.0) return grades[0];
        for (let i = 0; i < grades.length; i++) {
            if (gpas[grades[i]] < gpa) {
                return grades[i];
            }
        }
    }

    let term = null;
    let averageGPA = null;
    let difficulty: 'challenging'|'hard'|'fine'|'easy'|'a breeze' = 'fine';

    let data = null;
    $: getData(term);

    function getData(filterTerm=null) {
        let distributions = item.gradeDistributions;
        let total = {
            "A+": 0,
            "A": 0,
            "A-": 0,
            "B+": 0,
            "B": 0,
            "B-": 0,
            "C+": 0,
            "C": 0,
            "C-": 0,
            "D+": 0,
            "D": 0,
            "D-": 0,
            "F": 0,
            "P": 0,
            "NP": 0,
            "W": 0,
            "S": 0,
            "I": 0,
            "U": 0,
        }

        if (filterTerm === null || !distributions.find(d => d.term === filterTerm)) {
            for (let distribution of distributions) {
                for (let key of Object.keys(total)) {
                    total[key] += distribution[key] || 0;
                }
            }
        } else {
            // allow terms with multiple sections
            for (let distribution of distributions) {
                if (distribution.term !== filterTerm) continue;
                for (let key of Object.keys(total)) {
                    total[key] += distribution[key] || 0;
                }
            }
        }

        // remove students who haven't been graded
        let gradedStudents = Object.values(total).reduce((acc, value) => acc + value, 0);
        notGraded.forEach(key => gradedStudents -= total[key]);

        averageGPA = Object.entries(total).reduce((acc, [key, value]) => {
            return acc + (gpas[key] || 0) * value;
        }, 0) / gradedStudents;

        if (total.S === 0 && total.I === 0 && total.U === 0) {
            delete total.S;
            delete total.I;
            delete total.U;
        }
        if (total.W === 0) {
            delete total.W;
        }
        if (total.P === 0 && total.NP === 0) {
            delete total.P;
            delete total.NP;
        }

        difficulty = calculateDifficulty(averageGPA);

        data = {
                labels: Object.keys(total),
                datasets: [
                    {
                        label: 'Students',
                        data: Object.values(total),
                        backgroundColor: [
                            'rgba(255, 134,159,0.4)',
                            'rgba(98,  182, 239,0.4)',
                            'rgba(255, 218, 128,0.4)',
                            'rgba(113, 205, 205,0.4)',
                            'rgba(170, 128, 252,0.4)',
                            'rgba(255, 177, 101,0.4)',
                        ],
                        borderWidth: 2,
                        borderColor: [
                            'rgba(255, 134, 159, 1)',
                            'rgba(98,  182, 239, 1)',
                            'rgba(255, 218, 128, 1)',
                            'rgba(113, 205, 205, 1)',
                            'rgba(170, 128, 252, 1)',
                            'rgba(255, 177, 101, 1)',
                        ],
                    }
                ]
            }
        }
</script>

<div class="gradeDistribution">
    {#if data}
        {#if isNaN(averageGPA)}
            <div class="emptyState">We don't have insights for this course.</div>
        {:else}
            <div class="insights">
                <h2>{item.code.split(" - ")[0]} with {item.instructor.name.split(",")[0]} {term === null ? "might be" : "in " + prettyTerm(term) + " was"} <span class={difficulty}>{difficulty}</span></h2>
                <div class="gpa">
                    <span class="gpaText">GPA avg</span>
                    <b>{averageGPA.toFixed(2)} ({gradeFromGPA(averageGPA)})</b>
                </div>
            </div>
            <div class="chart">
                <div class="chartViews">
                    {#if item.gradeDistributions.length > 1}
                        <button on:click={() => term = null} class:active={term === null}>all</button>
                        {#each [...new Set(item.gradeDistributions.map(distribution => distribution.term))].toReversed() as distTerm}
                            <button on:click={() => (term = distTerm)} class:active={term === distTerm}>{prettyTerm(distTerm)}</button>
                        {/each}
                    {:else if item.gradeDistributions.length === 1}
                        <button class="active">{prettyTerm(item.gradeDistributions[0].term)}</button>
                    {/if}
                </div>
                <div class="chartInner">
                    <Bar
                        {data}
                        options={options}
                        plugins={[
                            {
                                id: 'legendMargin',
                                beforeInit: chart => {
                                    const fit = chart.legend.fit;
                                    chart.legend.fit = function () {
                                        fit.call(this);
                                        this.height += 12;
                                    };
                                }
                            }
                        ]}
                    />
                </div>
            </div>
        {/if}
    {:else}
        <div class="emptyState">Loading...</div>
    {/if}
</div>

<style lang="postcss">
    .gradeDistribution {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 4px;
        overflow: hidden;

        .emptyState {
            background-color: #0000002d;
            padding: 16px 20px;
            border-radius: 8px;
        }

        .insights {
            background-color: #0000002d;
            padding: 14px 20px;
            border-radius: 8px 8px 4px 4px;
            display: flex;
            flex-direction: row;
            align-items: center;
            gap: 10px;

            h2 {
                margin: 0;
                font-size: 1.35em;
                font-weight: 800;
                line-height: 1.25em;
                color: white;

                .breeze {
                    color: #00E676;
                }

                .easy {
                    color: #C6FF00;
                }

                .fine {
                    color: var(--primary);
                }

                .hard {
                    color: #FF6E40;
                }

                .challenging {
                    color: #FF5252;
                }
            }

            .gpa {
                display: flex;
                flex-direction: column;
                align-items: baseline;
                gap: 0px;
                margin-left: auto;
                flex-shrink: 0;

                .gpaText {
                    margin-bottom: -5px;
                    font-size: 0.8em;
                }

                b {
                    font-size: 1.4em;
                    font-weight: 800;
                    white-space: nowrap;
                    color: white;
                }

                @container main-panel (max-width: 550px) {
                    .gpaText {
                        display: none;
                    }

                    b {
                        background-color: var(--gray-900);
                        padding: 4px 8px;
                        border-radius: 6px;
                        font-size: 1.1em;
                    }
                }
            }
        }

        .chart {
            position: relative;
            width: 100%;
            box-sizing: border-box;
            background-color: #0000002d;
            border-radius: 4px 4px 8px 8px;
            padding: 8px 20px 12px 20px;

            .chartViews {
                position: absolute;
                right: 16px;
                top: 10px;
                z-index: 20;
                max-width: calc(100% - 200px);
                display: flex;
                flex-direction: row;
                gap: 3px;
                overflow-x: auto;
                white-space: nowrap;

                button {
                    font-size: 10px;
                    padding: 5px 10px;
                    border-radius: 4px;
                    background-color: var(--gray-900);
                    border: 2px solid var(--gray-800);
                    font-weight: 900;
                    color: white;
                    flex-shrink: 0;

                    &:first-child {
                        border-radius: 8px 4px 4px 8px;
                    }

                    &:last-child {
                        border-radius: 4px 8px 8px 4px;
                    }

                    &:only-child {
                        border-radius: 8px;
                    }

                    &.active {
                        background-color: var(--gray-300);
                        color: black;
                        border-color: var(--gray-400);
                    }
                }
            }

            .chartInner {
                height: 280px;
            }
        }
    }

    :global(.gradeDistribution canvas) {
        position: relative;
        max-height: 100% !important;
        max-width: 100% !important;
    }
</style>