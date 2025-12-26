<script lang="ts">
  import "./app.css";
  import NumberGrid from "./components/NumberGrid.svelte";
  import { BingoCard } from "./lib/bingoCard";
  import type { BingoLine } from "./lib/bingoCard";
  import { onMount } from "svelte";
  import { drawnNumbers } from "./lib/store";

  let cardNumbers1 = $state<number[][]>([]);
  let cardNumbers2 = $state<number[][]>([]);
  let bingoLines1 = $state<BingoLine[]>([]);
  let bingoLines2 = $state<BingoLine[]>([]);
  let drawnNumber = $state<number | null>(null);
  let bingoCard1 = $state<BingoCard | null>(null);
  let bingoCard2 = $state<BingoCard | null>(null);
  let isBingo1 = $state(false);
  let isBingo2 = $state(false);
  let autoDrawInterval = $state<ReturnType<typeof setInterval> | null>(null);
  let autoDrawIntervalTime = $state(500);
  let winner = $state<1 | 2 | null>(null);

  let allNumbersDrawn = $derived(drawnNumber === null);

  onMount(() => {
    startGame();
  });

  const startGame = () => {
    genNewCard();
    autoDraw();
  };

  const genNewCard = () => {
    const sharedDrawnSet = new Set<number>();
    bingoCard1 = new BingoCard(sharedDrawnSet);
    bingoCard2 = new BingoCard(sharedDrawnSet);
    cardNumbers1 = bingoCard1.getCard();
    cardNumbers2 = bingoCard2.getCard();
    drawnNumbers.set(sharedDrawnSet);
    winner = null;
    isBingo1 = false;
    isBingo2 = false;

    if (autoDrawInterval) {
      clearInterval(autoDrawInterval);
      autoDrawInterval = null;
    }
  };

  const drawNumber = () => {
    if (!bingoCard1) return;

    drawnNumber = bingoCard1.drawNumber();
    if (drawnNumber === null) {
      if (autoDrawInterval) {
        clearInterval(autoDrawInterval);
        autoDrawInterval = null;
      }
      return;
    }
    // Trigger store update to notify subscribers
    drawnNumbers.update((set) => set);
  };

  const autoDraw = () => {
    if (autoDrawInterval === null) {
      autoDrawInterval = setInterval(() => {
        drawNumber();
        if (isBingo1 || isBingo2) {
          clearInterval(autoDrawInterval!);
          autoDrawInterval = null;
        }
      }, autoDrawIntervalTime);
    } else {
      clearInterval(autoDrawInterval);
      autoDrawInterval = null;
    }
  };

  $effect(() => {
    // React to changes in drawnNumbers
    $drawnNumbers;

    if (bingoCard1 && bingoCard2) {
      const result1 = bingoCard1.checkBingo();
      const result2 = bingoCard2.checkBingo();

      const hadBingo1 = isBingo1;
      const hadBingo2 = isBingo2;

      isBingo1 = result1.hasBingo;
      isBingo2 = result2.hasBingo;
      bingoLines1 = result1.lines;
      bingoLines2 = result2.lines;

      // Determine winner (first to get bingo)
      if (!hadBingo1 && !hadBingo2) {
        if (isBingo1 && !isBingo2) {
          winner = 1;
        } else if (!isBingo1 && isBingo2) {
          winner = 2;
        } else if (isBingo1 && isBingo2) {
          winner = null; // Draw
        }
      }
    }
  });
</script>

<div>
  <div class="flex flex-col p-2 items-center">
    <h1 class="text-5xl mb-4 font-mono">Two Player Bingo Game</h1>

    {#if winner !== null}
      <div class="bg-yellow-400 text-black text-3xl font-bold py-4 px-8 rounded-lg mb-4 animate-pulse">
        {winner ? `Player ${winner} Wins!` : "It's a Draw!"}
      </div>
    {/if}

    <div class="flex flex-row space-x-8">
      {#if cardNumbers1 && bingoCard1}
        <div class="flex flex-col items-center" class:opacity-50={winner === 2}>
          <h2 class="text-3xl mb-4">
            Player 1
            {#if winner === 1}
              <span class="text-yellow-500">👑</span>
            {/if}
          </h2>
          <NumberGrid
            cardNumbers={cardNumbers1}
            {drawnNumbers}
            bingoLines={bingoLines1}
          />
          <p class="mt-2 text-xl font-bold" class:text-green-600={isBingo1}>
            {isBingo1 ? "BINGO!" : "No Bingo"}
          </p>
        </div>
      {/if}
      {#if cardNumbers2 && bingoCard2}
        <div class="flex flex-col items-center" class:opacity-50={winner === 1}>
          <h2 class="text-3xl mb-4">
            Player 2
            {#if winner === 2}
              <span class="text-yellow-500">👑</span>
            {/if}
          </h2>
          <NumberGrid
            cardNumbers={cardNumbers2}
            {drawnNumbers}
            bingoLines={bingoLines2}
          />
          <p class="mt-2 text-xl font-bold" class:text-green-600={isBingo2}>
            {isBingo2 ? "BINGO!" : "No Bingo"}
          </p>
        </div>
      {/if}
    </div>

    <div class="mt-8 flex flex-col items-center gap-4">
      <button
        class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
        onclick={startGame}
      >
        Start New Game
      </button>

      <button
        class="bg-green-500 hover:bg-green-700 text-white font-bold py-2 px-4 rounded"
        onclick={autoDraw}
      >
        {autoDrawInterval === null ? "Start Auto Draw" : "Stop Auto Draw"}
      </button>

      <div class="flex flex-col items-center gap-2">
        <label for="speed" class="text-lg font-semibold">Auto-Draw Speed: {autoDrawIntervalTime}ms</label>
        <input
          id="speed"
          type="range"
          min="100"
          max="2000"
          step="100"
          bind:value={autoDrawIntervalTime}
          class="w-64"
        />
        <div class="flex gap-2 text-sm">
          <span>Fast (100ms)</span>
          <span>↔</span>
          <span>Slow (2000ms)</span>
        </div>
      </div>
    </div>

    {#if allNumbersDrawn}
      <p class="text-xl mt-4 text-red-600 font-bold">All numbers have been drawn!</p>
    {/if}

    <div class="mt-4 flex flex-col justify-center items-center">
      <h2 class="text-2xl mb-2">Drawn Numbers ({$drawnNumbers.size}/75):</h2>
      <p class="text-xl max-w-4xl text-center">
        {Array.from($drawnNumbers).sort((a, b) => a - b).join(", ") || "None"}
      </p>
    </div>
  </div>
</div>
