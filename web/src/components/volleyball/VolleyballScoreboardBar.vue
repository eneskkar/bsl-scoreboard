<template>
  <div class="corner">

    <!-- Row: Team A -->
    <div class="row a">
  <div class="logo">
    <img v-if="teams?.A?.logoUrl" :src="teams.A.logoUrl" alt="A" />
  </div>
  <div class="abbr">{{ teams?.A?.name || "TEAM A" }}</div>
  <div class="score">{{ teams?.A?.points ?? 0 }}</div>
  <div class="serve"><span v-if="match?.serve === 'A'">●</span></div>

  <div
    v-if="alerts?.matchPoint === 'A'"
    class="point-badge match"
  >
    MATCH POINT
  </div>
  <div
    v-else-if="alerts?.setPoint === 'A'"
    class="point-badge"
  >
    SET POINT
  </div>
</div>

    <!-- Row: Team B -->
<div class="row b">
  <div class="logo">
    <img v-if="teams?.B?.logoUrl" :src="teams.B.logoUrl" alt="B" />
  </div>
  <div class="abbr">{{ teams?.B?.name || "TEAM B" }}</div>
  <div class="score">{{ teams?.B?.points ?? 0 }}</div>
  <div class="serve"><span v-if="match?.serve === 'B'">●</span></div>

  <div
    v-if="alerts?.matchPoint === 'B'"
    class="point-badge match"
  >
    MATCH POINT
  </div>
  <div
    v-else-if="alerts?.setPoint === 'B'"
    class="point-badge"
  >
    SET POINT
  </div>
</div>

    <!-- Set info -->
    <div class="setline">
      <span class="set-label">SETS</span>
      <div class="set-total">
        <span class="sets">{{ teams?.A?.setsWon ?? 0 }}</span>
        <span class="dash">–</span>
        <span class="sets">{{ teams?.B?.setsWon ?? 0 }}</span>
      </div>
      <span class="meta">SET {{ match?.currentSet ?? 1 }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  meta: Object,
  match: Object,
  teams: Object,
  alerts: Object,
  target: Number
});

const A = computed(() => props.teams?.A ?? {});
const B = computed(() => props.teams?.B ?? {});
const serve = computed(() => props.match?.serve ?? "A");
</script>

<style scoped>
.corner {
  position: absolute;
  top: 40px;
  left: 40px;
  width: 500px;
  user-select: none;
  font-family: var(--bsl-font, Arial, sans-serif);
  filter: drop-shadow(0 6px 12px rgba(0,0,0,.25));
}
.row {
  position: relative;
  display: grid;
  grid-template-columns: 76px minmax(0, 1fr) 76px 29px;
  align-items: center;
  height: 68px;
  box-sizing: border-box;
  border-radius: 4px;
  background: #101B2C;
  margin-bottom: 2px;
  overflow: visible;
}
.row.a { border-left: 6px solid #FFB800; }
.row.b { border-left: 6px solid #087BFF; }
.logo {
  width: 52px;
  height: 52px;
  justify-self: center;
  border-radius: 3px;
  background: #fff;
  display: grid;
  place-items: center;
  overflow: hidden;
}
.logo img {
  width: 100%;
  height: 100%;
  padding: 3px;
  box-sizing: border-box;
  object-fit: contain;
}
.abbr {
  min-width: 0;
  padding-right: 8px;
  font-weight: 900;
  font-size: 24px;
  text-transform: uppercase;
  color: #fff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.score, .serve {
  height: 100%;
  display: grid;
  place-items: center;
  background: #22344C;
}
.score {
  font-size: 42px;
  font-weight: 900;
  font-variant-numeric: tabular-nums;
  color: #fff;
}
.serve {
  border-radius: 0 4px 4px 0;
  font-size: 18px;
  color: #FFB800;
}
.setline {
  display: grid;
  grid-template-columns: 105px 1fr 105px;
  align-items: center;
  height: 43px;
  border-radius: 3px;
  overflow: hidden;
  background: #087BFF;
  color: #fff;
}
.set-label {
  padding-left: 16px;
  font-size: 15px;
  font-weight: 800;
}
.set-total {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  font-size: 26px;
  font-weight: 900;
  font-variant-numeric: tabular-nums;
}
.meta {
  height: 100%;
  display: grid;
  place-items: center;
  background: #FFB800;
  color: #101B2C;
  font-size: 18px;
  font-weight: 900;
}
.point-badge{
  position: absolute;
  top: 50%;
  left: 100%;
  transform: translateY(-50%);
  transform-origin: left center;

  min-width: 150px;
  height: 40px;
  padding: 0 18px 0 22px;

  display: inline-flex;
  align-items: center;
  justify-content: center;

  border-radius: 0 4px 4px 0;
  background: linear-gradient(90deg, #19d7ff 0%, #00a8ef 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 900;
  letter-spacing: 0.6px;
  line-height: 1;
  white-space: nowrap;

  box-shadow: 0 8px 18px rgba(0,0,0,0.22);
  animation: pointBadgeExpand 0.28s ease-out;
  z-index: 20;
}

.point-badge.match{
  min-width: 170px;
  background: linear-gradient(90deg, #ffb21c 0%, #ff6d00 100%);
}

@keyframes pointBadgeExpand {
  from {
    opacity: 0;
    transform: translateY(-50%) scaleX(0.15);
  }
  to {
    opacity: 1;
    transform: translateY(-50%) scaleX(1);
  }
}
</style>
