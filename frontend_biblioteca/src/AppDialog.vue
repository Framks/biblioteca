<script setup>
import { onBeforeUnmount, onMounted, ref, useId, watch } from 'vue'

const props = defineProps({ title: String, busy: Boolean })
const emit = defineEmits(['close'])
const dialog = ref(null)
const heading = ref(null)
const titleId = useId()

function requestClose() {
  if (!props.busy) emit('close')
}

onMounted(() => dialog.value.showModal())
onBeforeUnmount(() => dialog.value.close())
watch(() => props.title, () => heading.value.focus(), { flush: 'post' })
</script>

<template>
  <dialog ref="dialog" class="modal" :aria-labelledby="titleId"
    @cancel.prevent="requestClose" @click.self="requestClose">
    <div class="modal-head">
      <div>
        <span class="eyebrow">BIBLIOTECA COMUNITÁRIA</span>
        <h2 :id="titleId" ref="heading" tabindex="-1" autofocus>{{ title }}</h2>
      </div>
      <button type="button" class="icon-btn" aria-label="Fechar" :disabled="busy" @click="requestClose">×</button>
    </div>
    <div class="modal-body"><slot /></div>
  </dialog>
</template>
