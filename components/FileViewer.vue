<template>
    <div class="viewer">
      <iframe
        :src="pdfUrl"
        title="Jabari Crenshaw Resume">
      ></iframe>
      <p class="fallback">
        <a href="/Personal_Website/resume.pdf" target="_blank" rel="noopener">
        Open / Download Resume (PDF)
        </a>
      </p>
    </div>
</template>

<script lang="ts" setup>
import { onMounted, ref } from 'vue'

const fileName = 'Crenshaw_Resume_2026.pdf'
const pdfUrl = ref<string>(fileName)

onMounted(() => {
  const repoPrefix = window.location.pathname.startsWith('/Personal_Website')
    ? '/Personal_Website/'
    : '/'
  pdfUrl.value = `${repoPrefix}${fileName}`
})
</script>

<style lang="css" scoped>
.viewer {
  width: 100%;
  height: 85vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding-bottom: 24px;
}

iframe {
  width: min(85%, 900px);
  height: 100%;
  border: none;
  border-radius: 6px;
}

.fallback a {
  color: orange;
  text-decoration: none;
  font-style: italic;
}
</style>