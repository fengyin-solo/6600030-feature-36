<script setup lang="ts">
import { computed } from 'vue';
import { useFEAStore } from '../store/fea';
import { getColormapGradientStops, type ColormapName } from '../utils/fea-solver';

const store = useFEAStore();

function colormapPreviewBg(name: ColormapName): string {
  const stops = getColormapGradientStops(name);
  return `linear-gradient(to right, ${stops.map(([t, c]) => `${c} ${(t * 100).toFixed(1)}%`).join(', ')})`;
}

const groupedColormaps = computed(() => {
  const groups: Record<string, typeof store.colormapMetadata> = {
    perceptual: [],
    diverging: [],
    monochrome: [],
    default: [],
  };
  for (const m of store.colormapMetadata) {
    groups[m.category].push(m);
  }
  return groups;
});

const categoryLabels: Record<string, string> = {
  default: '经典',
  perceptual: '感知均匀（色弱友好）',
  diverging: '发散色图',
  monochrome: '单色（全色盲安全）',
};
</script>

<template>
  <div class="bg-slate-800 rounded-lg p-4 space-y-3">
    <h3 class="text-sm font-bold text-slate-200 border-b border-slate-700 pb-2">
      网格控制
    </h3>

    <!-- Preset buttons -->
    <div>
      <div class="text-xs text-slate-400 mb-1">预设模型</div>
      <div class="grid grid-cols-3 gap-1">
        <button
          @click="store.loadPreset('cantilever')"
          :class="store.selectedPreset === 'cantilever' ? 'bg-sky-700 text-white' : 'bg-slate-700 text-slate-400'"
          class="py-1.5 rounded text-[10px] font-medium hover:opacity-90 transition"
        >
          悬臂梁
        </button>
        <button
          @click="store.loadPreset('bridge')"
          :class="store.selectedPreset === 'bridge' ? 'bg-sky-700 text-white' : 'bg-slate-700 text-slate-400'"
          class="py-1.5 rounded text-[10px] font-medium hover:opacity-90 transition"
        >
          桥梁桁架
        </button>
        <button
          @click="store.loadPreset('frame')"
          :class="store.selectedPreset === 'frame' ? 'bg-sky-700 text-white' : 'bg-slate-700 text-slate-400'"
          class="py-1.5 rounded text-[10px] font-medium hover:opacity-90 transition"
        >
          简单框架
        </button>
      </div>
    </div>

    <!-- Solve button -->
    <button
      @click="store.solve()"
      class="w-full py-2 rounded text-xs font-bold bg-green-700 text-white hover:bg-green-600 transition"
    >
      ⚙ 求解 FEA
    </button>

    <!-- Deformed mesh toggle -->
    <label class="flex items-center gap-2 cursor-pointer">
      <input
        type="checkbox"
        :checked="store.showDeformed"
        @change="store.toggleDeformed()"
        class="accent-sky-500"
      />
      <span class="text-xs text-slate-300">显示变形网格</span>
    </label>

    <!-- Deformation scale -->
    <div>
      <div class="flex justify-between text-xs text-slate-400 mb-1">
        <span>变形缩放</span>
        <span class="text-sky-400 font-mono">{{ store.deformationScale }}x</span>
      </div>
      <input
        type="range"
        min="1"
        max="100"
        :value="store.deformationScale"
        @input="store.deformationScale = Number(($event.target as HTMLInputElement).value)"
        class="w-full h-1.5 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-sky-500"
      />
    </div>

    <!-- Heatmap mode -->
    <div>
      <div class="text-xs text-slate-400 mb-1">热力图模式</div>
      <div class="grid grid-cols-3 gap-1">
        <label class="cursor-pointer">
          <input type="radio" value="stress" v-model="store.heatmapMode" class="hidden peer" />
          <div class="text-center py-1.5 rounded text-[10px] font-medium peer-checked:bg-purple-700 peer-checked:text-white bg-slate-700 text-slate-400 transition">
            应力
          </div>
        </label>
        <label class="cursor-pointer">
          <input type="radio" value="strain" v-model="store.heatmapMode" class="hidden peer" />
          <div class="text-center py-1.5 rounded text-[10px] font-medium peer-checked:bg-purple-700 peer-checked:text-white bg-slate-700 text-slate-400 transition">
            应变
          </div>
        </label>
        <label class="cursor-pointer">
          <input type="radio" value="force" v-model="store.heatmapMode" class="hidden peer" />
          <div class="text-center py-1.5 rounded text-[10px] font-medium peer-checked:bg-purple-700 peer-checked:text-white bg-slate-700 text-slate-400 transition">
            轴力
          </div>
        </label>
      </div>
    </div>

    <!-- Colormap scheme -->
    <div>
      <div class="text-xs text-slate-400 mb-1 flex items-center justify-between">
        <span>配色方案</span>
        <span class="text-[10px] text-emerald-400">♿ 标记为色弱友好</span>
      </div>
      <div class="space-y-2">
        <template v-for="(maps, cat) in groupedColormaps" :key="cat">
          <div v-if="maps.length > 0" class="space-y-1">
            <div class="text-[10px] text-slate-500 font-medium">{{ categoryLabels[cat] }}</div>
            <div class="space-y-1">
              <label
                v-for="meta in maps"
                :key="meta.name"
                class="cursor-pointer block"
              >
                <input
                  type="radio"
                  :value="meta.name"
                  v-model="store.colormapName"
                  class="hidden peer"
                  @change="store.setColormap(meta.name)"
                />
                <div
                  class="rounded p-1.5 border transition bg-slate-900 text-slate-400 border-slate-700 hover:border-slate-600 peer-checked:bg-slate-700 peer-checked:border-emerald-500 peer-checked:text-white"
                >
                  <div class="flex items-center justify-between mb-1">
                    <div class="flex items-center gap-1.5">
                      <span class="text-[11px] font-medium">{{ meta.label }}</span>
                      <span
                        v-if="meta.colorblindFriendly"
                        class="text-[9px] bg-emerald-900/60 text-emerald-300 px-1 rounded"
                        title="色弱友好"
                      >♿</span>
                    </div>
                  </div>
                  <div
                    class="h-2.5 rounded-sm w-full"
                    :style="{ background: colormapPreviewBg(meta.name) }"
                  ></div>
                  <div class="text-[9px] text-slate-500 mt-0.5 peer-checked:text-slate-300">
                    {{ meta.description }}
                  </div>
                </div>
              </label>
            </div>
          </div>
        </template>
      </div>
    </div>

    <!-- Display stats -->
    <div class="border-t border-slate-700 pt-2">
      <div class="grid grid-cols-2 gap-2 text-xs">
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">最大应力</div>
          <div class="text-sm font-bold text-red-400">
            {{ store.result ? (store.maxStress / 1e6).toFixed(2) + ' MPa' : '—' }}
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">最大位移</div>
          <div class="text-sm font-bold text-amber-400">
            {{ store.result ? (store.maxDisplacement * 1000).toFixed(3) + ' mm' : '—' }}
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">单元数</div>
          <div class="text-sm font-bold text-slate-300">{{ store.model.elements.length }}</div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">节点数</div>
          <div class="text-sm font-bold text-slate-300">{{ store.model.nodes.length }}</div>
        </div>
      </div>
    </div>
  </div>
</template>
