<script lang="ts">
    import { searchFilters, listMode } from "../mainStore";
    import DropdownChip from "./DropdownChip.svelte";

    const opts = {
        "Grad": "Graduate",
        "Undergrad": "Undergraduate",
    }

    function onChange(value) {
        searchFilters.update((filters) => {
            filters[$listMode].undergraduate = value.length === 0 ? null : value.includes("Undergrad");
            return filters;
        })
    }

    $: values = $searchFilters[$listMode].undergraduate !== null ?
        ($searchFilters[$listMode].undergraduate ? ["Undergrad"] : ["Grad"]) :
        [];


</script>
    
    <DropdownChip multiple={false} label="Level" bind:value={values} options={opts} onChange={onChange} />