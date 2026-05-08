<script setup>
import TaskOne from "./components/TaskOne.vue";
import TaskTwo from "./components/TaskTwo.vue";
</script>

<template>
  <div class="section_author">
    <h3>Выполнил: Лобанов Александр Алексеевич, ст. гр. ИТ-24Д, Вариант 26</h3>
  </div>
  <TaskOne />
  <TaskTwo />
</template>

<style>
.section_author {
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px auto 0;
  width: 900px;
  border: 1px solid rgba(244, 243, 236, 0.5);
}
</style>
