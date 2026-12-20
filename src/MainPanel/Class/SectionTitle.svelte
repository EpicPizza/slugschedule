<script lang="ts">
    export let title: string;
</script>

<div class="sectionTitle">
    <div class="icon">
        <slot />
    </div>
    <p class="text">{title}</p>
</div>

<style lang="postcss">
    .sectionTitle {
        display: flex;
        align-items: center;
        gap: 4px;
        margin-top: 16px;
        margin-bottom: 4px;

        .icon {
            display: flex;
            align-items: center;
            font-size: 18px;
        }

        .text {
            margin: 0px;
            font-size: 16px;
            font-weight: 600;
            line-height: 2em;
            white-space: pre-line;
        }
    }
</style>
