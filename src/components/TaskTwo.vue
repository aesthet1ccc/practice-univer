<script setup>
import { ref } from "vue";

const result = ref();
const calculateSumOfCubes = () => {
  let sum = 0;
  for (let i = 25; i <= 125; i++) {
    sum += Math.pow(i, 3);
  }
  result.value = sum;
};
</script>

<template>
  <main class="section_taskTwo">
    <h1>Задание 2</h1>
    <h3 class="description_title">Описание задания:</h3>

    <p class="description">
      Составить программу вычисления суммы кубов чисел от 25 до 125.
    </p>
    <button @click="calculateSumOfCubes" class="button_calculate">
      Вычислить
    </button>
    <h2 class="result_value" v-if="result">Результат: {{ result }}</h2>
  </main>
</template>

<style>
.section_taskTwo {
  border-top: 1px solid rgba(244, 243, 236, 0.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 50px;
}
.button_calculate {
  border-radius: 8px;
  width: 150px;
  height: 40px;
  border: none;
  transition: transform 0.3s ease;

  margin-bottom: 10px;
}

.button_calculate:hover {
  transform: scale(1.1);
  border: 1px solid white;
}
.description {
  margin-bottom: 20px;
}
.description_title {
  margin: 10px 0 10px;
}
</style>
