<template>
  <div v-if="editingPlayer === -1">
    <div class="flex">
      <div
        class="flex pl-2.5 pr-3 py-1 text-cyan-600 bg-cyan-50 border-2 border-cyan-600 rounded-md font-semibold"
      >
        <InformationCircleIcon class="inline w-5 h-5 mt-[0.1875rem] mr-1.5" />
        <div>
          启用聚集效应会显著降低求解器速度。<br />
          如果不确定，建议保持禁用状态。
        </div>
      </div>
    </div>

    <div class="flex mt-4 gap-8 items-center">
      <label class="cursor-pointer">
        <input
          type="checkbox"
          v-model="store.isBunchingEnabled"
          class="mr-1 align-middle rounded"
        />
        启用聚集效应
      </label>

      <div class="flex">
        <Tippy
          class="inline-block cursor-help text-gray-600"
          max-width="500px"
          trigger="mouseenter click"
          placement="bottom"
          :delay="[200, 0]"
          :interactive="true"
        >
          <QuestionMarkCircleIcon class="inline w-5 h-5" />
          <div class="inline-block ml-0.5 text-sm underline">
            什么是聚集效应？
          </div>
          <template #content>
            <div class="px-1 py-0.5 text-justify">
              <div>
                聚集效应指的是由弃牌玩家范围引起的牌张移除效应。
                由于大多数玩家会用弱牌弃牌，剩余玩家持有强牌的概率会更高。
              </div>
              <div class="mt-3">
                此选项最多支持4个弃牌玩家（6人桌游戏）。通过输入弃牌玩家的范围并进行预计算，
                求解器可以考虑聚集效应。
              </div>
              <div class="mt-3">
                模拟是精确且精准的。这意味着求解器不会进行任何抽象或近似。
                但请注意，由于需要大量额外计算，启用聚集效应会显著降低求解器速度。
              </div>
            </div>
          </template>
        </Tippy>
      </div>
    </div>

    <div v-if="store.isBunchingEnabled" class="mt-6">
      <div class="flex gap-8">
        <div v-for="i in 4" :key="i">
          <div class="text-[1.0625rem]">弃牌范围 {{ i }}</div>
          <RangeMiniViewer
            class="w-44 h-44 mt-2 cursor-pointer"
            :player="i + 1"
            @click="editRange(i - 1)"
          />
          <input
            v-model="rangeTexts[i - 1]"
            type="text"
            :class="
              'w-44 mt-3 px-2 py-1 rounded-lg text-sm ' +
              (isRangeTextError[i - 1] ? ' input-error' : '')
            "
            @focus="($event.target as HTMLInputElement).select()"
            @change="onRangeTextChange(i - 1)"
          />
          <div class="mt-2 text-center">
            {{ numCombos[i - 1].toFixed(1) }} 种组合 ({{
              numCombos[i - 1] >= 0.9995 * ((52 * 51) / 2)
                ? "100"
                : ((numCombos[i - 1] * 100) / ((52 * 51) / 2)).toFixed(1)
            }}%)
          </div>
          <div class="flex mt-3 w-full justify-center gap-3">
            <button class="button-base button-blue" @click="invertRange(i - 1)">
              反转
            </button>
            <button class="button-base button-blue" @click="clearRange(i - 1)">
              清空
            </button>
          </div>
        </div>
      </div>

      <div class="flex mt-8 gap-3 items-center">
        <button
          class="button-base button-blue"
          :disabled="
            numCombos.every((x) => x === 0) ||
            store.isBunchingRunning ||
            store.isSolverRunning ||
            numThreads < 1 ||
            numThreads > 64 ||
            numThreads % 1 !== 0
          "
          @click="runPrecomputation"
        >
          运行预计算
        </button>
        <button
          class="button-base button-red"
          :disabled="!hasBunchingRun"
          @click="clearPrecomputation"
        >
          清空
        </button>
        <button
          v-if="!isBunchingPaused"
          class="button-base button-green"
          :disabled="!store.isBunchingRunning"
          @click="() => (pauseFlag = true)"
        >
          暂停
        </button>
        <button
          v-else
          class="button-base button-green"
          :disabled="
            store.isSolverRunning ||
            numThreads < 1 ||
            numThreads > 64 ||
            numThreads % 1 !== 0
          "
          @click="resumePrecomputation"
        >
          继续
        </button>

        <span class="pl-3">
          线程数:
          <input
            v-model="numThreads"
            type="number"
            :class="
              'w-20 ml-1.5 px-2 py-1 rounded-lg text-sm text-center ' +
              (numThreads < 1 || numThreads > 64 || numThreads % 1 !== 0
                ? 'input-error'
                : '')
            "
            min="1"
            max="64"
          />
        </span>
        <span class="pl-3">
          内存使用:
          {{
            ["-", "60MB", "60MB", "190MB", "3.5GB"][
              numCombos.filter((x) => x > 0).length
            ]
          }}
        </span>
      </div>

      <div class="mt-3">
        <span class="flex items-center">
          状态:
          <span
            v-if="store.isBunchingRunning"
            class="spinner inline-block ml-2 mr-2.5"
          ></span>
          {{ statusText }}
        </span>
        <span v-if="store.bunchingFlop.length > 0">
          [Flop:
          <span
            v-for="item in store.bunchingFlop.map(cardText)"
            :key="item.rank + item.suit"
            :class="'inline-block mx-px ' + item.colorClass"
            >{{ item.rank + item.suit }}</span
          >]
        </span>
      </div>
    </div>
  </div>

  <RangeEditor
    v-else
    :player="editingPlayer + 2"
    :default-text="rangeTextCopy"
    @save="saveEdit"
    @cancel="cancelEdit"
  />
</template>

<script setup lang="ts">
import { ref } from "vue";
import { useStore, useConfigStore } from "../store";
import { trimRegex, rangeRegex, cardText } from "../utils";
import * as invokes from "../invokes";

import RangeEditor from "./RangeEditor.vue";
import RangeMiniViewer from "./RangeMiniViewer.vue";
import { Tippy } from "vue-tippy";
import {
  InformationCircleIcon,
  QuestionMarkCircleIcon,
} from "@heroicons/vue/20/solid";

const store = useStore();
const configStore = useConfigStore();

const numThreads = ref(navigator.hardwareConcurrency || 1);

const editingPlayer = ref(-1);
const rangeTexts = ref(["", "", "", ""]);
const isRangeTextError = ref([false, false, false, false]);
const numCombos = ref([0, 0, 0, 0]);
const rangeTextCopy = ref("");

const statusText = ref("无聚集数据");
const flopCopy = ref<number[]>([]);
const hasBunchingRun = ref(false);
const isBunchingPaused = ref(false);
const terminateFlag = ref(false);
const pauseFlag = ref(false);
const elapsedTimeMs = ref(-1);

let startTime = 0;

const onUpdate = async (player: number) => {
  const weights = await invokes.rangeGetWeights(player + 2);
  for (let i = 0; i < 13 * 13; ++i) {
    store.ranges[player + 2][i] = weights[i] * 100;
  }
  isRangeTextError.value[player] = false;
};

const onUpdateLocal = async (player: number) => {
  rangeTexts.value[player] = await invokes.rangeToString(player + 2);
  numCombos.value[player] = await invokes.rangeNumCombos(player + 2);
};

const editRange = async (player: number) => {
  rangeTextCopy.value = await invokes.rangeToString(player + 2);
  store.headers["bunching"].push(`弃牌范围 ${player + 1}`);
  editingPlayer.value = player;
};

const onRangeTextChange = async (player: number) => {
  const trimmed = rangeTexts.value[player].replace(trimRegex, "$1").trim();
  const ranges = trimmed.split(",");

  if (ranges[ranges.length - 1] === "") {
    ranges.pop();
  }

  for (const range of ranges) {
    if (!rangeRegex.test(range)) {
      isRangeTextError.value[player] = true;
      return;
    }
  }

  const errorString = await invokes.rangeFromString(player + 2, trimmed);

  if (errorString) {
    isRangeTextError.value[player] = true;
  } else {
    await onUpdate(player);
    await onUpdateLocal(player);
  }
};

const invertRange = async (player: number) => {
  await invokes.rangeInvert(player + 2);
  await onUpdate(player);
  await onUpdateLocal(player);
};

const clearRange = async (player: number) => {
  await invokes.rangeClear(player + 2);
  await onUpdate(player);
  await onUpdateLocal(player);
};

const runPrecomputation = async () => {
  store.bunchingFlop = [];

  const errorString = await invokes.bunchingInit(configStore.board);
  if (errorString) {
    statusText.value = `错误: ${errorString}`;
    return;
  }

  statusText.value = "阶段 1/3 - 准备中...";
  flopCopy.value = configStore.board.slice(0, 3);
  hasBunchingRun.value = true;
  elapsedTimeMs.value = 0;
  await resumePrecomputation();
};

const clearPrecomputation = async () => {
  if (store.isBunchingRunning) {
    terminateFlag.value = true;
  } else {
    await invokes.bunchingClear();
    store.bunchingFlop = [];
    statusText.value = "No bunching data";
    hasBunchingRun.value = false;
    isBunchingPaused.value = false;
  }
};

const resumePrecomputation = async () => {
  store.isBunchingRunning = true;
  isBunchingPaused.value = false;
  startTime = performance.now();
  await invokes.setNumThreads(numThreads.value);

  while (true) {
    if (terminateFlag.value) {
      await invokes.bunchingClear();
      store.bunchingFlop = [];
    statusText.value = "无聚集数据";
      hasBunchingRun.value = false;
      break;
    }

    if (pauseFlag.value) {
      isBunchingPaused.value = true;
      break;
    }

    const [phase, percent] = await invokes.bunchingProgress();

    if (phase === 3 && percent === 100) {
      store.bunchingFlop = flopCopy.value;
      statusText.value = "聚集数据准备就绪!"
      break;
    }

    statusText.value = `阶段 ${phase}/3 - ${percent}% 已完成...`;
  }

  elapsedTimeMs.value += performance.now() - startTime;

  if (!terminateFlag.value && !pauseFlag.value) {
    statusText.value += ` (耗时: ${(elapsedTimeMs.value / 1000).toFixed(2)}秒)`;
  }

  store.isBunchingRunning = false;
  terminateFlag.value = false;
  pauseFlag.value = false;
};

const saveEdit = async () => {
  isRangeTextError.value[editingPlayer.value] = false;
  await onUpdateLocal(editingPlayer.value);
  store.headers["bunching"].pop();
  editingPlayer.value = -1;
};

const cancelEdit = async () => {
  rangeTexts.value[editingPlayer.value] = rangeTextCopy.value;
  await invokes.rangeFromString(editingPlayer.value + 2, rangeTextCopy.value);
  await onUpdate(editingPlayer.value);
  store.headers["bunching"].pop();
  editingPlayer.value = -1;
};
</script>
