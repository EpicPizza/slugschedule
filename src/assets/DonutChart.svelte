<script lang="ts">
    export let number;
    export let of;
    export let color;
    export let label = "";
    export let type = "number";

    let circumference = 350;
    let to = circumference * (1 - Math.max(number, 0) / of);
</script>

<div class="donut" style="--circumference: {circumference}; --to: {to}">
    <h1 style={type === "percent" ? "font-size: 1.8em" : ""}>{number < 10 ? Math.max(number, 0).toFixed(1) : number}{type === "percent" ? "%" : ""}</h1>
    <h2>{label}</h2>
    <svg width="135" height="135" xmlns="http://www.w3.org/2000/svg">
     <g>
      <title>Layer 1</title>
      <circle class="circle_animation" r="55.732" cy="67.5" cx="67.5" stroke-width="12" stroke-linecap="round" stroke={color} fill="none"/>
     </g>
    </svg>
</div>

<style>
.donut {
    position: relative;
    float: left;
    margin: -5px;
}

.donut h1 {
    text-align:center;
    position: absolute;
    line-height: 110px;
    width: 100%;
    margin: 0;
    z-index: 2;
    font-size: 2.5em;
}
.donut h2 {
    text-align:center;
    position: absolute;
    font-size: 13px;
    top: 75px;
    line-height: 16px;
    margin: 0 10px;
    width: calc(100% - 20px);
}

svg {
   -webkit-transform: rotate(-90deg);
    transform: rotate(-90deg);
}

.circle_animation {
  stroke-dasharray: var(--circumference); /* this value is the pixel circumference of the circle */
  stroke-dashoffset: var(--circumference);
}

.donut .circle_animation {
    animation: css 0.5s ease-out forwards;
}

@keyframes css {
    from {
        stroke-dashoffset: var(--circumference);
    }
    to {
        stroke-dashoffset: var(--to);
    }
}
</style>