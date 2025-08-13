<script setup>
import { ref, computed, onMounted } from 'vue';

const value1 = ref('1');
const option1 = ref([
  {
    text: '3x3',
    value: '1',
  },
  {
    text: '4x4',
    value: '2',
  },
  {
    text: '5x5',
    value: '3',
  },
]);

// 游戏状态
const board = ref([]);
const moves = ref(0);
const isSolved = ref(false);
const startTime = ref(null);
const elapsedTime = ref(0);
const timerInterval = ref(null);

// 计算当前网格大小
const gridSize = computed(() => {
  switch (value1.value) {
    case '1': return 3;
    case '2': return 4;
    case '3': return 5;
    default: return 3;
  }
});

// 计算游戏板
const list = computed(() => {
  const result = [];
  const size = gridSize.value;
  for (let i = 0; i < size; i++) {
    const row = [];
    for (let j = 0; j < size; j++) {
      const index = i * size + j;
      row.push(board.value[index] || '');
    }
    result.push(row);
  }
  return result;
});

// 判断指定位置的方块是否可以移动
const canMove = (index) => {
  if (isSolved.value) return false;

  const size = gridSize.value;
  const emptyIndex = board.value.indexOf('');
  const row = Math.floor(index / size);
  const col = index % size;
  const emptyRow = Math.floor(emptyIndex / size);
  const emptyCol = emptyIndex % size;

  // 只有在同行或同列且相邻时才能移动
  return (row === emptyRow && Math.abs(col - emptyCol) === 1) ||
    (col === emptyCol && Math.abs(row - emptyRow) === 1);
};

// 初始化游戏板
const initializeBoard = () => {
  const size = gridSize.value;
  const totalTiles = size * size;
  const newBoard = [];

  // 创建有序数组
  for (let i = 1; i < totalTiles; i++) {
    newBoard.push(i);
  }
  newBoard.push(''); // 空格

  // 打乱数组
  shuffleArray(newBoard);

  // 确保打乱后的游戏是可解的
  while (!isSolvable(newBoard, size)) {
    shuffleArray(newBoard);
  }

  board.value = newBoard;
  moves.value = 0;
  isSolved.value = false;
  elapsedTime.value = 0;

  // 开始计时
  if (timerInterval.value) {
    clearInterval(timerInterval.value);
  }
  startTime.value = Date.now();
  timerInterval.value = setInterval(() => {
    elapsedTime.value = Math.floor((Date.now() - startTime.value) / 1000);
  }, 1000);
};

// Fisher-Yates 洗牌算法
const shuffleArray = (array) => {
  for (let i = array.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [array[i], array[j]] = [array[j], array[i]];
  }
};

// 检查游戏是否可解
const isSolvable = (board, size) => {
  let inversions = 0;
  const flatBoard = board.filter(tile => tile !== '');

  for (let i = 0; i < flatBoard.length - 1; i++) {
    for (let j = i + 1; j < flatBoard.length; j++) {
      if (flatBoard[i] > flatBoard[j]) {
        inversions++;
      }
    }
  }

  if (size % 2 === 1) {
    return inversions % 2 === 0;
  } else {
    const emptyRowFromBottom = size - Math.floor(board.indexOf('') / size);
    if (emptyRowFromBottom % 2 === 1) {
      return inversions % 2 === 0;
    } else {
      return inversions % 2 === 1;
    }
  }
};

// 检查是否获胜
const checkWin = () => {
  const size = gridSize.value;
  const totalTiles = size * size;

  // 检查除了最后一个位置外，其他位置是否按顺序排列
  for (let i = 0; i < totalTiles - 1; i++) {
    if (board.value[i] !== i + 1) {
      return false;
    }
  }

  // 检查最后一个位置是否为空
  if (board.value[totalTiles - 1] !== '') {
    return false;
  }

  return true;
};

// 移动方块
const moveTile = (index) => {
  if (isSolved.value) return;

  // 复用 canMove 函数来判断是否可以移动
  if (!canMove(index)) return;

  const size = gridSize.value;
  const emptyIndex = board.value.indexOf('');

  // 交换位置
  [board.value[index], board.value[emptyIndex]] = [board.value[emptyIndex], board.value[index]];
  moves.value++;

  // 检查是否获胜
  if (checkWin()) {
    isSolved.value = true;
    clearInterval(timerInterval.value);
  }
};

// 格式化时间显示
const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
};

// 重新开始游戏
const restartGame = () => {
  initializeBoard();
};

// 监听游戏模式变化
const onModeChange = () => {
  initializeBoard();
};

// 组件挂载时初始化游戏
onMounted(() => {
  initializeBoard();
});
</script>

<template>
  <div class="game-container">
    <div class="header">
      <div class="demo">
        <span>模式选择：</span>
        <van-dropdown-menu style="width: 75px;">
          <van-dropdown-item v-model="value1" :options="option1" @change="onModeChange" />
        </van-dropdown-menu>
      </div>

      <div class="stats">
        <div class="stat-item">
          <span>步数: {{ moves }}</span>
        </div>
        <div class="stat-item">
          <span>时间: {{ formatTime(elapsedTime) }}</span>
        </div>
      </div>
    </div>

    <div class="board-container">
      <van-grid :column-num="gridSize">
        <div class="item" v-for="(item, rowIndex) in list" :key="rowIndex">
          <div class="van-grid-item" v-for="(tile, colIndex) in item" :key="colIndex" :class="{
            'empty': tile === '',
            'movable': tile !== '' && canMove(rowIndex * gridSize + colIndex)
          }" @click="moveTile(rowIndex * gridSize + colIndex)">
            {{ tile }}
          </div>
        </div>
      </van-grid>
    </div>

    <div class="controls">
      <van-button type="primary" @click="restartGame" round>
        重新开始
      </van-button>
    </div>

    <!-- 获胜提示 -->
    <van-overlay :show="isSolved" @click="restartGame">
      <div class="win-overlay" @click.stop>
        <div class="win-content">
          <van-icon name="success" size="60" color="#1989fa" />
          <h2>恭喜你赢了！</h2>
          <p>步数: {{ moves }} 步</p>
          <p>用时: {{ formatTime(elapsedTime) }}</p>
          <van-button type="primary" @click="restartGame" round>
            再来一局
          </van-button>
        </div>
      </div>
    </van-overlay>
  </div>
</template>

<style scoped>
.game-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
}

.demo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.stats {
  display: flex;
  gap: 20px;
}

.stat-item {
  font-size: 16px;
  font-weight: 500;
  color: #333;
}

.board-container {
  margin-bottom: 20px;
}

.van-grid {
  align-items: center;
  justify-content: space-around;
  border-bottom: 1px solid #ccc;
  border-right: 1px solid #ccc;
  width: 100%;
  max-width: 400px;
  margin: 0 auto;
}

.item {
  width: calc(100% / v-bind(gridSize));
  height: 100%;
}

.van-grid-item {
  height: calc(400px / v-bind(gridSize));
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f5f5f5;
  border-top: 1px solid #ccc;
  border-left: 1px solid #ccc;
  font-size: 24px;
  font-weight: 600;
  color: #352d2d;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.2s;
}

.van-grid-item:hover {
  background-color: #e0e0e0;
}

.van-grid-item.empty {
  background-color: white;
}

.van-grid-item.movable {
  background-color: #e3f2fd;
}

.van-grid-item.movable:hover {
  background-color: #bbdefb;
}

.controls {
  display: flex;
  justify-content: center;
}

.win-overlay {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
}

.win-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  background-color: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  text-align: center;
}

.win-content h2 {
  margin: 0;
  color: #333;
}

.win-content p {
  margin: 5px 0;
  color: #666;
  font-size: 16px;
}
</style>