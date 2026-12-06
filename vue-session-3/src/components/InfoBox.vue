<template>
  <section class="infobox">
    <header class="infobox__header">
      <slot name="header">Информация</slot>
    </header>
    <div class="infobox__body">
      <slot />
    </div>
    <footer v-if="$slots.footer" class="infobox__footer">
      <slot name="footer" />
    </footer>
  </section>
</template>

<style scoped>
.infobox {
  border: 1px solid #c7ced6;
  border-radius: 8px;
  margin-bottom: 12px;
  overflow: hidden;
  background: #fff;
}
.infobox__header {
  padding: 8px 14px;
  background: #eef3f1;
  font-weight: 600;
  color: #146645;
}
.infobox__body { padding: 14px; }
.infobox__footer {
  padding: 8px 14px;
  border-top: 1px solid #e1e5ea;
  font-size: 0.88rem;
  color: #4a5f69;
}
</style>