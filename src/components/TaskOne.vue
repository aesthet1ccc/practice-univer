<script setup>
import { ref } from "vue";

const x1 = ref();
const y1 = ref();
const x2 = ref();
const y2 = ref();
const x3 = ref();
const y3 = ref();

const result = ref("");
const getInfoAboutDot = () => {
  const s1 = x1.value * x1.value + y1.value * y1.value;
  const s2 = x2.value * x2.value + y2.value * y2.value;
  const s3 = x3.value * x3.value + y3.value * y3.value;

  if (s1 === s2 && s2 === s3 && s1 === s3) {
    result.value = "Все точки на одном расстоянии";
  } else if (s1 === s2 && s1 < s3) {
    result.value = "Первая и вторая точка ближе к началу координат";
  } else if (s1 === s3 && s1 < s2) {
    result.value = "Первая и третья точка ближе к началу координат";
  } else if (s2 === s3 && s2 < s1) {
    result.value = "Вторая и третья точка ближе к началу координат";
  } else if (s1 < s2 && s1 < s3) {
    result.value = "Первая точка ближе к началу координат";
  } else if (s2 < s1 && s2 < s3) {
    result.value = "Вторая точка ближе к началу координат";
  } else if (s3 < s1 && s3 < s2) {
    result.value = "Третья точка ближе к началу координат";
  }
};

const clearValues = () => {
  x1.value = null;
  y1.value = null;
  x2.value = null;
  y2.value = null;
  x3.value = null;
  y3.value = null;
  result.value = null;
};
</script>

<template>
  <main class="section_taskOne">
    <h1>Задание 1</h1>
    <div class="description">
      <h3 class="description_title">Описание задания:</h3>
      <p>Даны три точки с координатами (x1, y1), (x2, y2), (x3, y3).</p>
      <p>Определить, какая из них расположена ближе к началу координат.</p>
    </div>
    <div class="section_inputs">
      <h2>Введите координаты первой точки</h2>
      <div class="input_coordinate">
        <input
          type="number"
          placeholder="Координата x1"
          class="coordinate_X_input"
          v-model="x1"
        />
        <input
          type="number"
          placeholder="Координата y1"
          v-model="y1"
          class="coordinate_Y_input"
        />
      </div>
    </div>
    <div class="section_inputs">
      <h2>Введите координаты второй точки</h2>
      <div class="input_coordinate">
        <input
          type="number"
          placeholder="Координата x2"
          class="coordinate_X_input"
          v-model="x2"
        />
        <input
          type="number"
          placeholder="Координата y2"
          v-model="y2"
          class="coordinate_Y_input"
        />
      </div>
    </div>
    <div class="section_inputs">
      <h2>Введите координаты третьей точки</h2>
      <div class="input_coordinate">
        <input
          type="number"
          placeholder="Координата x3"
          v-model="x3"
          class="coordinate_X_input"
        />
        <input
          type="number"
          placeholder="Координата y3"
          v-model="y3"
          class="coordinate_Y_input"
        />
      </div>
    </div>
    <div class="group_buttons">
      <button
        @click="getInfoAboutDot"
        :disabled="!x1 || !x2 || !x3 || !y1 || !y2 || !y3"
      >
        Определить
      </button>
      <button @click="clearValues" :disabled="!result">
        Сбросить значения
      </button>
    </div>
    <h2 class="result_value" v-if="result">Результат: {{ result }}</h2>
  </main>
</template>
<style scoped>
.section_taskOne {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0px auto 40px;
}
.description {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 30px;
}
.description_title {
  margin: 10px 0 10px;
}
.coordinate_X_input {
  margin-right: 5px;
}
.coordinate_Y_input {
  margin-left: 5px;
}
input {
  box-sizing: border-box;
  padding-left: 12px;
  margin: 0;
  width: 210px;
  height: 40px;
  border: none;
  border-radius: 8px;
}
input:focus {
  box-shadow: 0 0 8px rgba(154, 164, 174, 0.4);
}
h2 {
  margin-bottom: 10px;
}
.result_value {
  margin-top: 20px;
}
.section_inputs {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.input_coordinate {
  display: flex;
  flex-wrap: wrap;

  margin-bottom: 20px;
}
button {
  border: 1px solid rgba(186, 205, 227, 0.4);
  /* margin-left: 20px; */
  width: 150px;
  height: 40px;
  transition: transform 0.3s ease;
  border-radius: 8px;

  margin-top: 20px;
}
button:hover {
  transform: scale(1.1);
  border: 1px solid white;
}
.group_buttons {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
}
</style>
