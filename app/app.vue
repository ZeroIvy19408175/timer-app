<template>
  <div :style="{ backgroundColor: backgroundColor }" :class="{ flashing: time <= 10 }" class="timer-container">
    <div v-if="!timerStarted" class="input-container">
      <input type="text" v-model="inputTime" placeholder="Enter time (e.g., 45:00)">
      <button @click="startTimer">Set Time</button>
    </div>
    <div v-if="timerStarted" :style="{ color: timerColor }" class="timer-display">{{ formatTime }}</div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const inputTime = ref('45:00');
const timerStarted = ref(false);
const initialTime = ref(60);
const time = ref(initialTime.value);
const timerColor = ref('white');
const backgroundColor = ref('black');

const formatTime = computed(() => {
  const minutes = Math.floor(time.value / 60).toString().padStart(2, '0');
  const seconds = (time.value % 60).toString().padStart(2, '0');
  return `${minutes}:${seconds}`;
});

let interval;

function parseTime(timeString) {
  const parts = timeString.split(':').map(Number);
  let seconds = 0;
  if (parts.length === 1) {
    seconds = parts[0];
  } else if (parts.length === 2) {
    seconds = parts[0] * 60 + parts[1];
  } else if (parts.length === 3) {
    seconds = parts[0] * 3600 + parts[1] * 60 + parts[2];
  }
  return seconds;
}

function startTimer() {
  const totalSeconds = parseTime(inputTime.value);
  initialTime.value = totalSeconds;
  time.value = totalSeconds;
  timerStarted.value = true;

  interval = setInterval(() => {
    if (time.value > 0) {
      time.value--;
      updateColor();
    } else {
      clearInterval(interval);
      explode();
    }
  }, 1000);
}

function updateColor() {
  const percentage = time.value / initialTime.value;
  if (percentage < 0.5) {
    const red = Math.floor(255 * (1 - (percentage - 0.1) / 0.4));
    timerColor.value = `rgb(255, ${255 - red}, ${255 - red})`;
  }
}

function explode() {
  timerColor.value = 'red';
  const audio = new Audio('https://www.myinstants.com/media/sounds/cs-go-c4-explosion.mp3');
  audio.play();
}
</script>

<style>
html, body {
  margin: 0;
  padding: 0;
  overflow: hidden;
}

.input-container {
  display: flex;
  flex-direction: column;
}

.timer-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  width: 100vw;
  transition: background-color 0.5s;
  overflow: hidden;
}

.timer-container.flashing {
  animation: flash 1s infinite;
}

.timer-display {
  font-size: 25vw;
  font-family: 'Roboto', sans-serif;
  font-weight: bold;
}

@keyframes flash {
  0%, 100% { background-color: black; }
  50% { background-color: red; }
}
</style>