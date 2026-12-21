<script setup lang="ts">
import GlassSelect from "./GlassSelect.vue";
import { computed } from "vue";
const props = defineProps<{
  modelValue: string;
  kind: "game" | "mod";
  disabled?: boolean;
}>();
defineEmits<{ "update:modelValue": [value: string] }>();
const sources = computed(() =>
  props.kind === "game"
    ? [
        { value: "auto", label: "自动选择" },
        { value: "official", label: "Minecraft 官方" },
        { value: "bmclapi", label: "BMCLAPI" },
        { value: "cernet", label: "CERNET 教育网镜像" },
        { value: "ustc", label: "中科大镜像 (USTC)" },
        { value: "zju", label: "浙江大学镜像 (ZJU)" },
        { value: "nju", label: "南京大学镜像 (NJU)" },
        { value: "lzu", label: "兰州大学镜像 (LZU)" },
        { value: "hit", label: "哈工大镜像 (HIT)" },
      ]
    : [
        { value: "auto", label: "自动选择" },
        { value: "modrinth", label: "Modrinth" },
        { value: "curseforge", label: "CurseForge" },
        { value: "bbsmc", label: "BBSMC" },
      ],
);
</script>
<template>
  <GlassSelect
    floating
    compact
    :id="`${kind}-download-source`"
    :model-value="modelValue"
    :disabled="disabled"
    :options="sources"
    @update:model-value="$emit('update:modelValue', $event)"
  />
</template>
