<script setup></script>
<template>
  <button type="button" class="main-page__button">
    <!--Кнопка переиспользуется но в 
  каждом компоненте  может быть разной и с разным содержимым для этого слот показывает что здесь 
  есть какой то текст ,но он у каждого компонента свой ( и в компоненте прописываем)-->
    <slot></slot>
  </button>
</template>

<style scoped>
.main-page__button {
  color: white;
  width: 335px;
  height: 68px;
  padding: 16px 10px;
  border: none;
  border-radius: 100px;
  background-color: var(--color-button);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;

  cursor: pointer;

  font-family: Roboto, sans-serif;
  font-size: 24px;
  font-weight: 400;
  line-height: 36px;
}
</style>
