<script setup lang="ts">
import { shallowRef } from 'vue'

/*** 游戏只加载随安装包提供的上游静态文件，入口列表可继续扩充。 */
const games = [
  { id: '2048', name: '2048', description: '合并数字 · 方向键' },
  { id: 'minesweeper', name: '扫雷', description: '找出地雷 · 左右键' },
  { id: 'sliding-puzzle', name: '数字华容道', description: '移动方块 · 鼠标' },
  { id: 'sudoku', name: '数独', description: '填入数字 · 鼠标与键盘' },
  { id: 'memory', name: '翻牌配对', description: '找出相同图案 · 鼠标' },
  { id: 'connect4', name: '四子棋', description: '连成四枚棋子 · 人机对弈' },
  { id: 'wordle', name: '英语猜词', description: '六次机会猜五字母单词 · 不限时' },
  { id: 'remake', name: '人生重开模拟器', description: '选择天赋 · 重开人生' },
  { id: 'xian', name: '玄枢录', description: '文字修仙 · 放置历练' },
  { id: 'xiuxian-idle', name: '放置修仙', description: '散修渡劫 · 道友奇遇' },
  { id: 'xiuxianguaji', name: '文字修仙', description: '离线修炼 · 化身养成' }
] as const
const selected = shallowRef<(typeof games)[number] | null>(null)
const emit = defineEmits<{ home: [] }>()
</script>

<template>
  <section class="game-hub" aria-label="游戏板块">
    <div v-if="selected" class="game-bar">
      <button type="button" @click="selected = null">返回游戏列表</button>
      <strong>{{ selected.name }}</strong>
      <button type="button" @click="emit('home')">主菜单</button>
    </div>
    <iframe v-if="selected" :key="selected.id" class="game-frame"
      :src="`./games/${selected.id}/index.html`" :title="selected.name"
      sandbox="allow-scripts allow-same-origin allow-downloads" />
    <template v-else>
      <h1>游戏</h1>
      <p>选择一款游戏，随时可返回主菜单。</p>
      <div class="game-list">
        <button v-for="game in games" :key="game.id" type="button" @click="selected = game">
          <strong>{{ game.name }}</strong><small>{{ game.description }}</small>
        </button>
      </div>
    </template>
  </section>
</template>

<style scoped>
.game-hub { display: flex; flex: 1; flex-direction: column; min-height: 0; padding: 10px; }
.game-hub h1 { margin: 4px 0; font-size: 18px; }
.game-hub p { margin: 2px 0 10px; font-size: 12px; color: #ffffffa8; }
.game-list { display: flex; flex-direction: column; overflow: auto; scrollbar-width: none; }
.game-list::-webkit-scrollbar { display: none; }
.game-list button { display: flex; align-items: center; margin-bottom: 6px; padding: 10px 12px; border: 1px solid #ffffff30; border-radius: 6px; background: #ffffff10; color: inherit; text-align: left; cursor: pointer; }
.game-list button:hover { background: #ffffff20; }
.game-list strong { min-width: 90px; font-size: 14px; }
.game-list small { color: #ffffffa8; font-size: 11px; }
.game-bar { display: flex; align-items: center; flex: none; margin-bottom: 7px; }
.game-bar strong { flex: 1; margin-left: 8px; font-size: 12px; }
.game-bar button { padding: 4px 7px; border: 1px solid #ffffff40; border-radius: 4px; background: #ffffff12; color: inherit; font-size: 11px; cursor: pointer; }
.game-frame { flex: 1; width: 100%; min-height: 0; border: 0; border-radius: 5px; background: transparent; }
</style>
