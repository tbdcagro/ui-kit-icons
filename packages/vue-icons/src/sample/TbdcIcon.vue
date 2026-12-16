<template>
  <IconComponent />
</template>

<script lang="ts" setup>
import { computed } from "vue";
import type { IconsSize } from "../types/IconSize";

const props = defineProps<{
  size?: IconsSize;
  title?: string;
  clickable?: boolean;
}>();

// Declarado para que `@click` entre no tipo do componente. O template gerado
// repassa o clique do <svg> via $emit, mantendo o mesmo comportamento de antes
// (o listener caía como atributo nativo no <svg>).
defineEmits<{
  click: [event: MouseEvent];
}>();

const className = computed(() => [
  "ui-kit-icon",
  props.size,
  {
    "is-clickable": props.clickable,
  },
]);
</script>
<style lang="scss" src="../scss/_main.scss" />
