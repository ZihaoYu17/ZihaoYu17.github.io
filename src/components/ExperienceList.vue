<script setup>
import { computed } from 'vue'
import { convertMarkdownToHtml } from '../utils'
import expJson from '../content/experience.json'

const expArr = computed(() => {
  return expJson.map(item => ({
    ...item,
    summaryHtml: item.summary ? convertMarkdownToHtml(item.summary) : '',
    highlightsHtml: (item.highlights || []).map(h => convertMarkdownToHtml(h))
  }))
})
</script>

<template>
  <h2 style="font-size: 20pt">💼 Experience</h2>
  <div class="exp-item" v-for="(exp, index) in expArr" :key="index">
    <div class="exp-header">
      <div>
        <span class="exp-role">{{ exp.role }}</span>
        <span class="exp-company"> @ {{ exp.company }}</span>
        <span class="exp-location"> ({{ exp.location }})</span>
      </div>
      <span class="exp-date">{{ exp.date }}</span>
    </div>
    <div class="exp-summary tight-list" v-if="exp.summaryHtml" v-html="exp.summaryHtml"></div>
    <ul class="exp-bullets" v-if="exp.highlightsHtml.length">
      <li v-for="(hl, hIdx) in exp.highlightsHtml" :key="hIdx" class="tight-list" v-html="hl"></li>
    </ul>
  </div>
</template>
