<template>
  <div>
    <apexchart
      width="500"
      type="bar"
      :options="chartOptions"
      :series="series"
      class="mt-20 mb-20 shadow-lg"
    ></apexchart>
  </div>
</template>

<script>
export default {
  props: ["costCalc"],
  data: () => ({
    chartOptions: {
      chart: {
        id: "vuechart-example",
        fontFamily: "Inter, sans-serif",
        foreColor: "#111111",
      },
      title: {
        text: "Rolls-Royce Meeting Efficiency Calculator",
        style: { color: "#10069F" },
      },
      colors: ["#10069F", "#006dff", "#00bfbd", "#8a8a8f"],
      grid: { borderColor: "#E5E5EA" },
      xaxis: {
        categories: [1991, 1992, 1993, 1994, 1995, 1996, 1997, 1998],
      },
    },
    series: [
      {
        name: "Meeting cost",
        data: [30, 40, 35, 50, 49, 60, 70, 91],
      },
    ],
  }),
};
</script>

<style></style>
