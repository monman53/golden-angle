<script setup lang="ts">
const n = ref(100);
const points = computed(() => {
  const angle = (360 * (1 + Math.sqrt(5))) / 2; // Golden angle in degrees
  const pointsArray = [];

  for (let i = 0; i < n.value; i++) {
    const theta = angle * i * (Math.PI / 180); // Convert to radians
    const r = Math.sqrt(n.value - i) * 10; // Spiral radius grows with the square root of i
    const x = r * Math.cos(theta);
    const y = r * Math.sin(theta);
    pointsArray.push({ x, y });
  }

  return pointsArray;
});
const width = ref(0);
const height = ref(0);
const updateDimensions = () => {
  width.value = window.innerWidth;
  height.value = window.innerHeight;
};
onMounted(() => {
  window.addEventListener("resize", updateDimensions);
  updateDimensions();
});
</script>
<template>
  <div class="overlay">
    <h1>Golden Angle</h1>
    <input v-model="n" type="range" min="0" step="1" max="1000" />
  </div>
  <svg
    :height="height"
    :width="width"
    :viewBox="`-${width / 2} -${height / 2} ${width} ${height}`"
  >
    <circle
      v-for="(point, index) in points"
      :key="index"
      :cx="point.x"
      :cy="point.y"
      :r="Math.log(n - index + 10)"
      fill="white"
    />
  </svg>
</template>
<style>
html {
  background-color: black;
}
.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* display: flex; */
  /* flex-direction: column; */
  /* align-items: center; */
  /* justify-content: center; */
  color: white;
}
html,
body {
  margin: 0;
  padding: 0;
  overflow: hidden;
}
input {
  width: 100%;
  margin: 20px 0;
}
</style>
