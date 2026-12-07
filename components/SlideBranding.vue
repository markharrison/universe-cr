<template>
  <div class="slide-branding" role="img" aria-label="GitHub">
    <StackIcon name="github" />
  </div>
</template>

<style scoped>
.slide-branding {
  position: absolute;
  z-index: 10;
  inset: 0 0 auto;
  display: flex;
  justify-content: flex-end;
  padding: 14px 20px 0;
  border-top: 4px solid var(--deck-accent);
  pointer-events: none;
}
</style>
