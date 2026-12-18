<template>
  <div class="mission" :class="[{ active: isActive }, mission.status]">
    <div class="name">
      <h1>Misión // {{ mission.slug }}</h1>
      <h2>{{ mission.name }}</h2>
    </div>
    <div class="status" :class="mission.status">
      {{ missionStatus }}
      <img :src="icon" />
    </div>
  </div>
</template>

<script>
export default {
  components: {},
  props: {
    mission: {
      type: Object,
      required: true,
    },
    selected: {
      type: String,
      required: true,
    },
  },
  computed: {
    icon() {
      return `/icons/mission-${this.mission.status}.svg`;
    },
    missionStatus() {
      if (this.mission.status === "start") return "Informe\nActual";
      if (this.mission.status === "partial-success") return "Éxito\nParcial";
      if (this.mission.status === "success") return "Misión\nExitosa";
      if (this.mission.status === "failure") return "Misión\nFallida";
    },
    isActive() {
      return this.mission.slug === this.selected;
    },
  },
};
</script>
