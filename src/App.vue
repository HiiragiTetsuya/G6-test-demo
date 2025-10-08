<template>
  <div class="workflow-container">
    <header class="header">
      <h1>G6 demo</h1>
    </header>
    <div class="canvas-container">
      <div class="toolbar">
        <button @click="fitView">适应画布</button>
        <button @click="zoomIn">放大</button>
        <button @click="zoomOut">缩小</button>
        <button @click="resetZoom">重置缩放</button>
      </div>
      <WorkflowCanvas ref="workflowCanvas" />
    </div>
  </div>
</template>

<script>
import WorkflowCanvas from './components/WorkflowCanvas.vue'

export default {
  name: 'App',
  components: {
    WorkflowCanvas
  },
}
</script>