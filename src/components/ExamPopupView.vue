<template>
    <div class="ep-root" :class="rootClass">
        <div class="ep-inner">
            <div class="ep-spacer" />

            <div class="ep-center">
                <div class="ep-timer" :class="{ 'is-countdown': isCountingDown }">{{ timerDisplay }}</div>
            </div>

            <div class="ep-side">
                <div class="ep-meta">
                    <span class="ep-subject">{{ phaseLabel }}</span>
                </div>

                <div class="ep-controls">
                    <button v-if="!finished" class="ep-btn ep-btn-primary" @click="start">{{ ctaLabel }}</button>
                    <button v-if="started && !finished" class="ep-btn" @click="skip">다음</button>
                    <button v-if="started" class="ep-btn" @click="reset">초기화</button>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { computed, onMounted } from 'vue';
import { DEFAULT_SOUND_PRESET } from '../soundPresets.js';
import { useTimer } from '../useTimer.js';

const {
    countdownRemaining,
    currentPhase,
    currentStudyNum,
    finished,
    isBreak,
    isCountingDown,
    isWarning,
    nextSubjectName,
    running,
    started,
    studyTotal,
    timeStr,
    applySettings,
    reset,
    skip,
    start,
} = useTimer();

const phaseLabel = computed(() => {
    if (finished.value) return '시험 종료';
    if (isCountingDown.value) return '준비 시간';
    if (isBreak.value) return '쉬는 시간';
    return currentPhase.value?.name ?? '';
});

const timerDisplay = computed(() => {
    if (finished.value) return '00:00';
    if (isCountingDown.value) return String(countdownRemaining.value).padStart(2, '0');
    return started.value ? timeStr.value : '15:00';
});

const ctaLabel = computed(() => {
    if (isCountingDown.value) return '취소';
    if (!started.value) return '시작';
    return running.value ? '일시정지' : '계속';
});

const rootClass = computed(() => ({
    'is-warning': isWarning.value,
    'is-finished': finished.value,
}));

onMounted(() => {
    applySettings({
        mode: 'skct',
        min: 15,
        sec: 0,
        breakMin: 1,
        breakSec: 0,
        repeatCount: 1,
        soundPreset: DEFAULT_SOUND_PRESET,
        startDelayEnabled: true,
        startDelaySec: 10,
    });
});
</script>

<style scoped>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

.ep-root {
    position: fixed;
    inset: 0;
    background: #b51212;
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.ep-root.is-finished {
    background: #8e1010;
}

.ep-inner {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 4px 14px;
}

.ep-spacer,
.ep-side {
    flex: 0 0 200px;
}

.ep-center {
    flex: 1 1 auto;
    min-width: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.ep-timer {
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: clamp(48px, 6.2vw, 82px);
    font-weight: 700;
    line-height: 1;
    letter-spacing: -0.08em;
    white-space: nowrap;
}

.ep-timer.is-countdown {
    font-size: clamp(54px, 6.7vw, 88px);
    letter-spacing: 0;
}

.ep-root.is-warning .ep-timer {
    animation: blink 0.9s ease-in-out infinite alternate;
}

@keyframes blink {
    to {
        opacity: 0.4;
    }
}

.ep-side {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    justify-content: center;
    gap: 8px;
}

.ep-meta {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    min-height: 18px;
}

.ep-subject {
    font-size: 14px;
    font-weight: 700;
    white-space: nowrap;
    line-height: 1;
}

.ep-controls {
    display: flex;
    justify-content: flex-end;
    gap: 6px;
    flex-wrap: nowrap;
    align-items: center;
}

.ep-btn {
    padding: 8px 14px;
    border: 1.5px solid rgba(255, 255, 255, 0.58);
    background: transparent;
    color: #fff;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 5px;
    white-space: nowrap;
    transition: background 0.15s;
}

.ep-btn:hover {
    background: rgba(255, 255, 255, 0.14);
}

.ep-btn-primary {
    background: rgba(255, 255, 255, 0.2);
    border-color: #fff;
    padding: 9px 18px;
    font-size: 14px;
}

.ep-btn-primary:hover {
    background: rgba(255, 255, 255, 0.35);
}

@media (max-width: 980px) {
    .ep-spacer {
        display: none;
    }

    .ep-side {
        flex-basis: 180px;
    }

    .ep-subject {
        font-size: 14px;
    }
}

@media (max-width: 760px) {
    .ep-inner {
        padding: 6px 10px;
        gap: 10px;
    }

    .ep-side {
        flex-basis: 150px;
    }

    .ep-controls {
        gap: 4px;
        flex-wrap: wrap;
        justify-content: flex-end;
    }

    .ep-btn {
        padding: 6px 10px;
        font-size: 12px;
    }

    .ep-btn-primary {
        padding: 7px 12px;
        font-size: 12px;
    }
}
</style>
