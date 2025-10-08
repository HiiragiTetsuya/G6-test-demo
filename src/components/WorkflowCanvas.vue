<template>
  <div class="workflow-editor">
    <!-- 工具栏 -->
    <div class="toolbar">
      <el-button-group>
        <el-button type="primary" @click="addNode('model')" plain class="plain-hover-white">
          <el-icon><Cpu /></el-icon>
          模型节点
        </el-button>
        <el-button type="warning" @click="addNode('process')" plain class="plain-hover-white">
          <el-icon><Setting /></el-icon>
          处理节点
        </el-button>
        <el-button type="success" @click="addNode('api')" plain class="plain-hover-white">
          <el-icon><Link /></el-icon>
          API节点
        </el-button>
      </el-button-group>
      
      <el-divider direction="vertical" />
      
      <el-button-group>
        <el-button @click="fitView">
          <el-icon><FullScreen /></el-icon>
          适应画布
        </el-button>
        <el-button @click="clearCanvas">
          <el-icon><Delete /></el-icon>
          清空画布
        </el-button>
      </el-button-group>
    </div>

    <!-- 主要内容区域 -->
    <div class="main-content">
      <!-- 画布区域 -->
      <div class="canvas-area" :class="{ 'with-config': showConfigPanel }">
        <div id="g6-canvas"></div>
        <!-- 节点添加菜单 -->
        <el-card 
          v-if="showAddMenu" 
          class="add-menu"
          :style="{ left: addMenuPosition.x + 'px', top: addMenuPosition.y + 'px' }"
          shadow="always"
          size="small"
        >
          <template #header>
            <div class="add-menu-header">
              <span>添加节点</span>
              <el-button text @click="hideAddMenu" size="small" />
            </div>
          </template>
          <el-space direction="vertical" alignment="start">
            <el-button 
              type="primary" 
              text 
              @click="addConnectedNode('model')" 
              class="add-menu-item"
            >
              <el-icon><Cpu /></el-icon>
              模型节点
            </el-button>
            <el-button 
              type="warning" 
              text 
              @click="addConnectedNode('process')" 
              class="add-menu-item"
            >
              <el-icon><Setting /></el-icon>
              处理节点
            </el-button>
            <el-button 
              type="success" 
              text 
              @click="addConnectedNode('api')" 
              class="add-menu-item"
            >
              <el-icon><Link /></el-icon>
              API节点
            </el-button>
          </el-space>
        </el-card>
      </div>

      <!-- 配置面板 -->
      <el-drawer
        v-model="showConfigPanel"
        :title="selectedNodeConfig.title"
        direction="rtl"
        size="400px"
        :before-close="handleDrawerClose"
      >
        <el-form v-if="selectedNode" :model="selectedNode" label-width="100px">
          <!-- 模型节点配置 -->
          <template v-if="selectedNode.nodeType === 'model'">
            <el-form-item label="模型名称">
              <el-input v-model="selectedNode.modelName" placeholder="输入模型名称" />
            </el-form-item>
            
            <el-form-item label="模型类型">
              <el-select v-model="selectedNode.modelType" placeholder="选择模型类型">
                <el-option label="GPT" value="gpt" />
                <el-option label="Claude" value="claude" />
                <el-option label="Gemini" value="gemini" />
                <el-option label="自定义" value="custom" />
              </el-select>
            </el-form-item>
            
            <el-form-item label="温度参数">
              <el-slider
                v-model="selectedNode.temperature"
                :min="0"
                :max="2"
                :step="0.1"
                show-stops
              />
            </el-form-item>
            
            <el-form-item label="最大令牌数">
              <el-input-number
                v-model="selectedNode.maxTokens"
                :min="1"
                :max="10000"
                controls-position="right"
              />
            </el-form-item>
            
            <el-form-item label="系统提示">
              <el-input
                v-model="selectedNode.systemPrompt"
                type="textarea"
                :rows="4"
                placeholder="输入系统提示..."
              />
            </el-form-item>
          </template>

          <!-- 处理节点配置 -->
          <template v-if="selectedNode.nodeType === 'process'">
            <el-form-item label="处理类型">
              <el-select v-model="selectedNode.processType" placeholder="选择处理类型">
                <el-option label="二分类判断" value="binary_classification" />
                <el-option label="文本过滤" value="text_filter" />
                <el-option label="数据转换" value="data_transform" />
              </el-select>
            </el-form-item>
            
            <template v-if="selectedNode.processType === 'binary_classification'">
              <el-form-item label="判断条件">
                <el-input
                  v-model="selectedNode.condition"
                  type="textarea"
                  :rows="3"
                  placeholder="输入判断条件..."
                />
              </el-form-item>
              
              <el-form-item label="True分支">
                <el-input v-model="selectedNode.trueBranch" placeholder="True分支标签" />
              </el-form-item>
              
              <el-form-item label="False分支">
                <el-input v-model="selectedNode.falseBranch" placeholder="False分支标签" />
              </el-form-item>
            </template>
          </template>

          <!-- API节点配置 -->
          <template v-if="selectedNode.nodeType === 'api'">
            <el-form-item label="API名称">
              <el-input v-model="selectedNode.apiName" placeholder="输入API名称" />
            </el-form-item>
            
            <el-form-item label="请求URL">
              <el-input v-model="selectedNode.apiUrl" placeholder="https://api.example.com" />
            </el-form-item>
            
            <el-form-item label="请求方法">
              <el-select v-model="selectedNode.method" placeholder="选择请求方法">
                <el-option label="GET" value="GET" />
                <el-option label="POST" value="POST" />
                <el-option label="PUT" value="PUT" />
                <el-option label="DELETE" value="DELETE" />
              </el-select>
            </el-form-item>
            
            <el-form-item label="API Key">
              <el-input
                v-model="selectedNode.apiKey"
                type="password"
                placeholder="输入API密钥"
                show-password
              />
            </el-form-item>
            
            <el-form-item label="请求头">
              <el-input
                v-model="selectedNode.headers"
                type="textarea"
                :rows="3"
                placeholder='{"Content-Type": "application/json"}'
              />
            </el-form-item>
            
            <el-form-item label="请求体模板">
              <el-input
                v-model="selectedNode.bodyTemplate"
                type="textarea"
                :rows="4"
                placeholder="输入请求体模板..."
              />
            </el-form-item>
          </template>
        </el-form>
        
        <template #footer>
          <el-button @click="closeConfigPanel">取消</el-button>
          <el-button type="primary" @click="saveNodeConfig">保存配置</el-button>
        </template>
      </el-drawer>
    </div>
  </div>
</template>

<script>
import G6 from '@antv/g6'
import {
  Cpu,
  Setting,
  Link,
  FullScreen,
  Delete,
  Close,
  Check,
} from '@element-plus/icons-vue'

export default {
  name: 'WorkflowCanvas',
  components: {
    Cpu,
    Setting,
    Link,
    FullScreen,
    Delete,
    Close,
    Check,
  },
  data() {
    return {
      graph: null,
      nodeCounter: 0,
      workflowData: {
        nodes: [],
        edges: []
      },
      // 节点类型配置
      nodeTypes: {
        model: {
          label: '模型节点',
          icon: '🤖',
          color: { bg: '#e6f7ff', border: '#1890ff', text: '#1890ff' },
          defaultConfig: {
            modelName: '',
            modelType: 'gpt',
            temperature: 0.7,
            maxTokens: 1000,
            systemPrompt: ''
          }
        },
        process: {
          label: '处理节点',
          icon: '⚙️',
          color: { bg: '#fff7e6', border: '#fa8c16', text: '#fa8c16' },
          defaultConfig: {
            processType: 'binary_classification',
            condition: '',
            trueBranch: 'True',
            falseBranch: 'False'
          }
        },
        api: {
          label: 'API节点',
          icon: '🌐',
          color: { bg: '#f6ffed', border: '#52c41a', text: '#52c41a' },
          defaultConfig: {
            apiName: '',
            apiUrl: '',
            method: 'POST',
            apiKey: '',
            headers: '{"Content-Type": "application/json"}',
            bodyTemplate: ''
          }
        }
      },
      // UI状态
      showConfigPanel: false,
      selectedNode: null,
      showAddMenu: false,
      addMenuPosition: { x: 0, y: 0 },
      sourceNodeForAdd: null,
      hoveredNode: null
    }
  },
  computed: {
    selectedNodeConfig() {
      if (!this.selectedNode) return {}
      const nodeType = this.selectedNode.nodeType
      return {
        title: `配置${this.nodeTypes[nodeType].label}`,
        ...this.nodeTypes[nodeType]
      }
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.initGraph()
      this.loadDefaultWorkflow()
    })
    
    // 监听窗口大小变化
    window.addEventListener('resize', this.handleResize)
  },
  beforeUnmount() {
    if (this.graph) {
      this.graph.destroy()
    }
    window.removeEventListener('resize', this.handleResize)
  },
  methods: {
    initGraph() {
      const self = this
      
      // 注册自定义节点
      G6.registerNode('workflow-node', {
        draw(cfg, group) {
          const { label, nodeType, description } = cfg
          const width = (cfg.size && cfg.size[0]) || 220
          const height = (cfg.size && cfg.size[1]) || 90

          // 获取节点类型配置
          const nodeConfig = self.nodeTypes[nodeType] || self.nodeTypes.model
          const colors = nodeConfig.color

          // 绘制渐变背景
          const rect = group.addShape('rect', {
            attrs: {
              x: -width / 2,
              y: -height / 2,
              width,
              height,
              radius: 12,
              fill: colors.bg,
              stroke: colors.border,
              lineWidth: 3,
              shadowColor: 'rgba(0, 0, 0, 0.1)',
              shadowBlur: 8,
              shadowOffsetX: 2,
              shadowOffsetY: 2,
              cursor: 'pointer'
            },
            name: 'rect-shape'
          })

          // 添加图标背景圆
          group.addShape('circle', {
            attrs: {
              x: -width / 2 + 35,
              y: 0,
              r: 20,
              fill: colors.border,
              opacity: 0.8
            },
            name: 'icon-bg'
          })

          // 添加节点图标
          group.addShape('text', {
            attrs: {
              x: -width / 2 + 35,
              y: 0,
              text: nodeConfig.icon,
              fontSize: 18,
              fill: '#fff',
              textAlign: 'center',
              textBaseline: 'middle',
              fontWeight: 'bold'
            },
            name: 'icon-text'
          })

          // 添加主标题
          group.addShape('text', {
            attrs: {
              x: -width / 2 + 70,
              y: -12,
              text: label,
              fontSize: 16,
              fontWeight: 'bold',
              fill: colors.text,
              textAlign: 'left',
              textBaseline: 'middle'
            },
            name: 'title-text'
          })

          // 添加描述文本
          if (description) {
            group.addShape('text', {
              attrs: {
                x: -width / 2 + 70,
                y: 8,
                text: description,
                fontSize: 12,
                fill: '#666',
                textAlign: 'left',
                textBaseline: 'middle'
              },
              name: 'desc-text'
            })
          }

          // 添加右侧+按钮（悬停时显示）
          const addButton = group.addShape('circle', {
            attrs: {
              x: width / 2 + 20,
              y: 0,
              r: 14,
              fill: colors.border,
              stroke: '#fff',
              lineWidth: 2,
              cursor: 'pointer',
              opacity: 0,
              shadowColor: 'rgba(0, 0, 0, 0.2)',
              shadowBlur: 4
            },
            name: 'add-button'
          })

          group.addShape('text', {
            attrs: {
              x: width / 2 + 20,
              y: 0,
              text: '+',
              fontSize: 18,
              fill: '#fff',
              textAlign: 'center',
              textBaseline: 'middle',
              cursor: 'pointer',
              opacity: 0,
              fontWeight: 'bold'
            },
            name: 'add-button-text'
          })

          return rect
        },
        getAnchorPoints() {
          return [
            [0, 0.5], // 左侧中点
            [1, 0.5], // 右侧中点
            [0.5, 0], // 上侧中点
            [0.5, 1]  // 下侧中点
          ]
        }
      })

      // 注册自定义边
      G6.registerEdge('workflow-edge', {
        draw(cfg, group) {
          const startPoint = cfg.startPoint
          const endPoint = cfg.endPoint
          
          const path = group.addShape('path', {
            attrs: {
              stroke: '#1890ff',
              lineWidth: 2,
              path: [
                ['M', startPoint.x, startPoint.y],
                ['L', endPoint.x, endPoint.y]
              ],
              endArrow: {
                path: G6.Arrow.triangle(8, 8, 0),
                fill: '#1890ff'
              }
            },
            name: 'path-shape'
          })

          // 添加边标签
          if (cfg.label) {
            const midX = (startPoint.x + endPoint.x) / 2
            const midY = (startPoint.y + endPoint.y) / 2
            
            group.addShape('text', {
              attrs: {
                x: midX,
                y: midY - 10,
                text: cfg.label,
                fontSize: 12,
                fill: '#666',
                textAlign: 'center',
                textBaseline: 'middle',
                background: {
                  fill: '#fff',
                  padding: [2, 4],
                  radius: 2
                }
              },
              name: 'edge-label'
            })
          }

          return path
        }
      })

      const grid = new G6.Grid({
        img: 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGRlZnM+PHBhdHRlcm4gaWQ9ImdyaWQiIHdpZHRoPSI0MCIgaGVpZ2h0PSI0MCIgcGF0dGVyblVuaXRzPSJ1c2VyU3BhY2VPblVzZSI+PHBhdGggZD0iTSAwIDEwIEwgNDAgMTAgTSAxMCAwIEwgMTAgNDAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2U4ZTllYSIgc3Ryb2tlLXdpZHRoPSIxIi8+PC9wYXR0ZXJuPjwvZGVmcz48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSJ1cmwoI2dyaWQpIi8+PC9zdmc+'
      });

      // 创建图实例
      const container = document.getElementById('g6-canvas')
      this.graph = new G6.Graph({
        container: 'g6-canvas',
        width: container.clientWidth,
        height: container.clientHeight,
        modes: {
          default: ['drag-canvas', 'zoom-canvas', 'drag-node']
        },
        defaultNode: {
          type: 'workflow-node',
          size: [220, 90]
        },
        defaultEdge: {
          type: 'workflow-edge'
        },
        layout: {
          type: 'dagre',
          rankdir: 'LR',
          align: 'UL',
          nodesep: 30,
          ranksep: 100,
          controlPoints: true
        },
        plugins: [grid]
      })

      // 监听节点点击事件 - 打开配置面板
      this.graph.on('node:click', (evt) => {
        const { target, item, x, y } = evt
        const model = item.getModel()
        const bbox = item.getBBox()
        
        // 计算+按钮的位置（节点右侧）
        const addButtonX = bbox.maxX + 20
        const addButtonY = bbox.centerY
        
        // 检查点击位置是否在+按钮区域内（圆形区域，半径14px）
        const distance = Math.sqrt(Math.pow(x - addButtonX, 2) + Math.pow(y - addButtonY, 2))
        
        if (distance <= 14) {
          // 点击了+按钮
          evt.stopPropagation()
          this.showAddNodeMenu(evt, item)
        } else {
          // 点击节点其他部分打开配置面板
          this.openConfigPanel(model)
        }
      })

      // 监听节点悬停事件 - 显示+按钮
      this.graph.on('node:mouseenter', (evt) => {
        const { item } = evt
        const group = item.getContainer()
        const addButton = group.find(e => e.get('name') === 'add-button')
        const addButtonText = group.find(e => e.get('name') === 'add-button-text')
        
        if (addButton) {
          addButton.attr('opacity', 1)
          addButtonText.attr('opacity', 1)
        }
        this.hoveredNode = item
      })

      // 监听节点离开事件 - 隐藏+按钮
      this.graph.on('node:mouseleave', (evt) => {
        const { item } = evt
        const group = item.getContainer()
        const addButton = group.find(e => e.get('name') === 'add-button')
        const addButtonText = group.find(e => e.get('name') === 'add-button-text')
        
        if (addButton) {
          addButton.attr('opacity', 0)
          addButtonText.attr('opacity', 0)
        }
        this.hoveredNode = null
      })

      // 监听节点右键事件 - 删除节点
      this.graph.on('node:contextmenu', (evt) => {
        evt.preventDefault()
        const { item } = evt
        const model = item.getModel()
        this.deleteNode(model.id)
      })

      // 监听画布点击事件
      this.graph.on('canvas:click', () => {
        this.hideAddMenu()
      })

      // 监听画布空白区域点击事件
      this.graph.on('click', (evt) => {
        // 如果点击的不是节点或边，就隐藏菜单
        if (!evt.item) {
          this.hideAddMenu()
        }
      })

      // 监听画布拖拽开始事件 - 拖动画布时隐藏菜单
      this.graph.on('dragstart', (evt) => {
        if (evt.target && evt.target.get('type') === 'canvas') {
          this.hideAddMenu()
        }
      })

      // 监听画布拖拽事件 - 移动画布时隐藏菜单
      this.graph.on('drag', (evt) => {
        if (evt.target && evt.target.get('type') === 'canvas') {
          this.hideAddMenu()
        }
      })

      // 监听画布缩放事件 - 缩放画布时隐藏菜单
      this.graph.on('wheelzoom', () => {
        this.hideAddMenu()
      })

      // 监听画布平移事件 - 平移画布时隐藏菜单
      this.graph.on('translate', () => {
        this.hideAddMenu()
      })

      // 监听画布空白处点击事件
      this.graph.on('canvas:click', (evt) => {
        // 检查是否点击了空白区域（不是节点或边）
        const { target } = evt
        if (target && target.get('name') === 'grid-container') {
          this.hideAddMenu()
        }
      })

      // 监听布局完成事件
      this.graph.on('afterlayout', () => {
        this.graph.fitView(50)
      })
    },

    // 渲染工作流
    renderWorkflow() {
      this.graph.data(this.workflowData)
      this.graph.render()
    },

    // 加载默认工作流
    loadDefaultWorkflow() {
      this.nodeCounter = 3 // 因为我们预先创建了3个节点
      this.workflowData = {
        nodes: [
          {
            id: 'model-1',
            label: '模型节点',
            description: '未配置的模型节点',
            nodeType: 'model',
            ...this.nodeTypes.model.defaultConfig
          },
          {
            id: 'process-2',
            label: '处理节点',
            description: '未配置的处理节点',
            nodeType: 'process',
            ...this.nodeTypes.process.defaultConfig
          },
          {
            id: 'api-3',
            label: 'API节点',
            description: '未配置的API节点',
            nodeType: 'api',
            ...this.nodeTypes.api.defaultConfig
          }
        ],
        edges: [
          {
            source: 'model-1',
            target: 'process-2',
            label: ''
          },
          {
            source: 'process-2',
            target: 'api-3',
            label: ''
          }
        ]
      }
      this.renderWorkflow()
    },

    // 添加节点
    addNode(nodeType, position = null) {
      this.nodeCounter++
      const nodeConfig = this.nodeTypes[nodeType]
      
      const newNode = {
        id: `${nodeType}-${this.nodeCounter}`,
        label: nodeConfig.label,
        description: `未配置的${nodeConfig.label}`,
        nodeType: nodeType,
        ...nodeConfig.defaultConfig
      }

      if (position) {
        newNode.x = position.x
        newNode.y = position.y
      }

      this.workflowData.nodes.push(newNode)
      this.renderWorkflow()
      
      return newNode
    },

    // 显示添加节点菜单
    showAddNodeMenu(evt, sourceItem) {
      // 获取节点在画布上的位置
      const nodeModel = sourceItem.getModel()
      const bbox = sourceItem.getBBox()
      
      // 计算节点右侧位置（+按钮位置）
      const nodeRightX = bbox.maxX + 20
      const nodeCenterY = bbox.centerY
      
      // 将节点右侧位置转换为画布坐标
      const canvasPoint = this.graph.getCanvasByPoint(nodeRightX, nodeCenterY)
      
      this.addMenuPosition = {
        x: canvasPoint.x + 20, // 在+按钮右侧显示
        y: canvasPoint.y - 60 // 稍微向上偏移
      }
      this.sourceNodeForAdd = sourceItem
      this.showAddMenu = true
    },

    // 添加连接的节点
    addConnectedNode(nodeType) {
      if (!this.sourceNodeForAdd) return
      
      const sourceModel = this.sourceNodeForAdd.getModel()
      const newNode = this.addNode(nodeType)
      
      // 创建连接
      this.workflowData.edges.push({
        source: sourceModel.id,
        target: newNode.id
      })
      
      this.renderWorkflow()
      this.hideAddMenu()
    },

    // 隐藏添加菜单
    hideAddMenu() {
      this.showAddMenu = false
      this.sourceNodeForAdd = null
    },

    // 删除节点
    deleteNode(nodeId) {
      if (confirm('确定要删除这个节点吗？')) {
        // 删除节点
        this.workflowData.nodes = this.workflowData.nodes.filter(node => node.id !== nodeId)
        
        // 删除相关的边
        this.workflowData.edges = this.workflowData.edges.filter(edge => 
          edge.source !== nodeId && edge.target !== nodeId
        )
        
        this.renderWorkflow()
        this.closeConfigPanel()
      }
    },

    // 打开配置面板
    openConfigPanel(nodeModel) {
      // 找到对应的节点数据
      const node = this.workflowData.nodes.find(n => n.id === nodeModel.id)
      if (node) {
        this.selectedNode = { ...node }
        this.showConfigPanel = true
      }
    },

    // 关闭配置面板
    closeConfigPanel() {
      this.showConfigPanel = false
      this.selectedNode = null
    },

    // 保存节点配置
    saveNodeConfig() {
      if (!this.selectedNode) return
      
      // 更新节点数据
      const nodeIndex = this.workflowData.nodes.findIndex(n => n.id === this.selectedNode.id)
      if (nodeIndex !== -1) {
        this.workflowData.nodes[nodeIndex] = { ...this.selectedNode }
        
        // 更新节点显示
        const nodeConfig = this.nodeTypes[this.selectedNode.nodeType]
        this.workflowData.nodes[nodeIndex].label = this.selectedNode.modelName || 
          this.selectedNode.apiName || 
          nodeConfig.label
        this.workflowData.nodes[nodeIndex].description = '已配置'
        
        this.renderWorkflow()
      }
      
      this.closeConfigPanel()
    },

    // 处理抽屉关闭
    handleDrawerClose(done) {
      this.$confirm('确定要关闭配置面板吗？未保存的更改将丢失。', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        done()
        this.closeConfigPanel()
      }).catch(() => {
        // 取消关闭
      })
    },

    // 工具栏方法
    fitView() {
      this.graph.fitView(50)
    },

    clearCanvas() {
      if (confirm('确定要清空画布吗？')) {
        this.workflowData = { nodes: [], edges: [] }
        this.nodeCounter = 0
        this.renderWorkflow()
        this.closeConfigPanel()
      }
    },

    // 处理窗口大小变化
    handleResize() {
      if (this.graph) {
        const container = document.getElementById('g6-canvas')
        this.graph.changeSize(container.clientWidth, container.clientHeight)
        this.graph.fitView(50)
      }
    }
  }
}
</script>

<style scoped>
.workflow-editor {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f8f9fa;
}

.toolbar {
  padding: 12px 16px;
  background: white;
  border-bottom: 1px solid #e8e9ea;
  display: flex;
  align-items: center;
  gap: 12px;
}

/* 自定义按钮hover样式 */
.toolbar .el-button-group .el-button.plain-hover-white:hover {
  color: white !important;
}

.toolbar .el-button-group .el-button.plain-hover-white.el-button--primary:hover {
  background-color: #409eff !important;
  border-color: #409eff !important;
}

.toolbar .el-button-group .el-button.plain-hover-white.el-button--warning:hover {
  background-color: #e6a23c !important;
  border-color: #e6a23c !important;
}

.toolbar .el-button-group .el-button.plain-hover-white.el-button--success:hover {
  background-color: #67c23a !important;
  border-color: #67c23a !important;
}

.main-content {
  flex: 1;
  display: flex;
  position: relative;
}

.canvas-area {
  flex: 1;
  position: relative;
  transition: margin-right 0.3s ease;
}

.canvas-area.with-config {
  margin-right: 350px;
}

#g6-canvas {
  width: 100%;
  height: 100%;
}

.add-menu {
  position: absolute;
  z-index: 1000;
  min-width: 180px;
}

.add-menu-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 500;
}

.add-menu-item {
  display: block;
  width: 100%;
  margin-bottom: 8px;
  text-align: left;
  padding: 8px 12px;
}
</style>