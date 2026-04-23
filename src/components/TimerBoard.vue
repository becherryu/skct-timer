<template>
    <div class="timer-panel" :class="{ 'is-compact-view': isCompactView, 'is-exam-view': isExamView }">
        <template v-if="isExamView">
            <div class="exam-shell">
                <div class="exam-timer-strip">
                    <div class="exam-strip-actions">
                        <slot name="actions" />
                    </div>
                    <div class="timer exam-timer" :class="{ warning: isWarning, idle: !started, 'is-countdown': isCountingDown }">
                        <template v-if="isCountingDown">
                            <span class="countdown-value">{{ countdownRemaining }}</span>
                            <span class="countdown-unit">초</span>
                        </template>
                        <template v-else>
                            {{ started ? timeStr : defaultTimeStr }}
                        </template>
                    </div>
                </div>

                <div class="exam-layout">
                    <section class="exam-board">
                        <div class="exam-board-header">
                            <div class="exam-board-meta">
                                <span class="phase-label" :class="{ 'is-break': isBreak }">{{ phaseMetaLabel }}</span>
                                <span class="exam-board-subject" :class="{ 'is-break': isBreak }">{{ subjectTitle }}</span>
                            </div>
                            <a
                                class="exam-link-button"
                                :href="linkareerUrl"
                                target="_blank"
                                rel="noreferrer"
                            >
                                링커리어 열기
                            </a>
                        </div>

                        <div class="exam-problem-shell">
                            <div class="exam-problem-frame">
                                <div class="exam-problem-title">문항 영역</div>
                                <div class="exam-problem-stage">
                                    <div class="exam-problem-copy">
                                        실제 링커리어 문제는 보안상 이 화면에 직접 붙일 수 없어서, 버튼으로 원본 문제를 바로 열게 했습니다.
                                    </div>
                                    <div class="exam-problem-helper">
                                        오른쪽 패널에 답 선택을 적어두고, 아래 `다음` 버튼으로 문항 진행을 맞춰 쓰는 방식입니다.
                                    </div>
                                </div>
                            </div>

                            <div class="exam-question-row">
                                <button
                                    v-for="item in questionButtons"
                                    :key="item"
                                    class="exam-question-pill"
                                    :class="{ active: item === currentQuestion }"
                                    type="button"
                                    @click="currentQuestion = item"
                                >
                                    {{ item }}
                                </button>
                            </div>
                        </div>
                    </section>

                    <aside class="exam-sidebar">
                        <section class="exam-side-box">
                            <div class="exam-side-title">메모장</div>
                            <textarea
                                v-model="memoText"
                                class="exam-memo"
                                placeholder="풀이 메모"
                            />
                        </section>

                        <section class="exam-side-box">
                            <div class="exam-side-title">이전 Ans</div>
                            <div class="exam-answer-history">
                                <div
                                    v-for="item in recentAnswers"
                                    :key="`answer-${item.question}`"
                                    class="exam-history-item"
                                >
                                    <span>{{ item.question }}번</span>
                                    <strong>{{ item.choice }}번</strong>
                                </div>
                                <div v-if="!recentAnswers.length" class="exam-history-empty">아직 선택한 답이 없습니다.</div>
                            </div>
                        </section>

                        <section class="exam-side-box exam-side-box-calculator">
                            <div class="exam-side-title">계산기</div>
                            <div class="exam-choice-panel">
                                <button
                                    v-for="choice in answerChoices"
                                    :key="choice"
                                    class="exam-choice-button"
                                    :class="{ active: selectedAnswer === choice }"
                                    type="button"
                                    @click="selectAnswer(choice)"
                                >
                                    {{ choice }}
                                </button>
                            </div>
                            <div class="exam-calc-screen">{{ calcDisplay || '0' }}</div>
                            <div class="exam-calc-grid">
                                <button
                                    v-for="key in calculatorKeys"
                                    :key="key"
                                    class="exam-calc-key"
                                    type="button"
                                    @click="handleCalculatorKey(key)"
                                >
                                    {{ key }}
                                </button>
                            </div>
                        </section>
                    </aside>
                </div>

                <div class="exam-bottom-bar">
                    <div class="exam-step-rail">
                        <div
                            v-for="(item, index) in displaySequence"
                            :key="`${item.type}-${index}-${item.virtual ? 'virtual' : 'real'}`"
                            class="step"
                            :class="[
                                item.type,
                                getStepState(item, index),
                                { virtual: item.virtual, 'show-label': shouldShowStepLabel(item) },
                            ]"
                        >
                            <div v-if="item.type === 'countdown'" class="dot countdown-dot">
                                <svg class="countdown-play" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                                    <path class="countdown-play-path" d="M5 3.5l6.2 4.5L5 12.5v-9z" />
                                </svg>
                            </div>
                            <div v-else class="dot" />
                            <span class="step-label">{{ getStepLabel(item) }}</span>
                        </div>
                    </div>

                    <div class="controls exam-controls">
                        <button v-if="started" class="btn-sub" @click="$emit('reset')">초기화</button>
                        <button class="btn-main exam-next-button" @click="handleNext">
                            {{ started ? '다음' : actionLabel }}
                        </button>
                    </div>
                </div>
            </div>
        </template>

        <template v-else>
            <div class="timer-top-row">
                <div class="phase-meta">
                    <span class="phase-label" :class="{ 'is-break': isBreak }">
                        {{ phaseMetaLabel }}
                    </span>
                    <span v-if="nextSubjectName" class="next-label">다음 -> {{ nextSubjectName }}</span>
                </div>
                <slot name="actions" />
            </div>

            <div class="timer-main">
                <div class="subject-name" :class="{ 'is-break': isBreak }">
                    {{ subjectTitle }}
                </div>

                <div
                    class="timer"
                    :class="{ warning: isWarning, 'is-break': isBreak, idle: !started, 'is-countdown': isCountingDown }"
                >
                    <template v-if="isCountingDown">
                        <span class="countdown-value">{{ countdownRemaining }}</span>
                        <span class="countdown-unit">초</span>
                    </template>
                    <template v-else>
                        {{ started ? timeStr : defaultTimeStr }}
                    </template>
                </div>

                <div class="progress-wrap">
                    <div
                        class="progress-fill"
                        :class="{ warning: isWarning, 'is-break': isBreak }"
                        :style="{ width: (started ? progressPct : 0) + '%' }"
                    />
                </div>

                <div
                    class="steps"
                    :class="{ 'custom-steps': activeTabId !== 'skct', 'skct-steps': activeTabId === 'skct' }"
                    :style="stepsStyle"
                >
                    <template
                        v-for="(item, index) in displaySequence"
                        :key="`${item.type}-${index}-${item.virtual ? 'virtual' : 'real'}`"
                    >
                        <div
                            class="step"
                            :class="[
                                item.type,
                                getStepState(item, index),
                                { virtual: item.virtual, 'show-label': shouldShowStepLabel(item) },
                            ]"
                        >
                            <div v-if="item.type === 'countdown'" class="dot countdown-dot">
                                <svg class="countdown-play" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                                    <path class="countdown-play-path" d="M5 3.5l6.2 4.5L5 12.5v-9z" />
                                </svg>
                            </div>
                            <div v-else class="dot" />
                            <span class="step-label">{{ getStepLabel(item) }}</span>
                        </div>
                    </template>
                </div>

                <div class="controls">
                    <button v-if="started" class="btn-sub" @click="$emit('reset')">초기화</button>
                    <button class="btn-main" @click="$emit('start')">
                        {{ actionLabel }}
                    </button>
                    <button v-if="started" class="btn-sub" @click="$emit('skip')">다음</button>
                </div>
            </div>
        </template>
    </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue';

const props = defineProps({
    activeTabId: { type: String, required: true },
    activeTabLabel: { type: String, required: true },
    countdownRemaining: { type: Number, required: true },
    currentPhase: { type: Object, default: null },
    currentStudyNum: { type: Number, required: true },
    defaultTimeStr: { type: String, required: true },
    isCompactView: { type: Boolean, required: true },
    isExamView: { type: Boolean, required: true },
    isBreak: { type: Boolean, required: true },
    isCountingDown: { type: Boolean, required: true },
    isWarning: { type: Boolean, required: true },
    nextSubjectName: { type: String, default: null },
    progressPct: { type: Number, required: true },
    running: { type: Boolean, required: true },
    sequence: { type: Array, required: true },
    startDelayEnabled: { type: Boolean, required: true },
    startDelaySeconds: { type: Number, required: true },
    started: { type: Boolean, required: true },
    stepStatus: { type: Function, required: true },
    studyTotal: { type: Number, required: true },
    timeStr: { type: String, required: true },
});

const displaySequence = computed(() => {
    const baseSequence =
        props.activeTabId !== 'skct' && props.sequence.length === 1 && props.sequence[0]?.type === 'subject'
            ? [...props.sequence, { type: 'break', name: '휴식', virtual: true, showLabel: true }]
            : props.sequence;

    if (props.startDelayEnabled && props.startDelaySeconds > 0) {
        return [{ type: 'countdown', name: '준비', virtual: true, showLabel: true }, ...baseSequence];
    }

    return baseSequence;
});

const stepsStyle = computed(() =>
    props.activeTabId === 'skct' ? { '--step-count': String(displaySequence.value.length) } : {}
);

const subjectTitle = computed(() => {
    if (props.isCountingDown) return '준비';
    return props.started
        ? props.currentPhase?.name
        : props.activeTabId === 'skct'
          ? 'SKCT 모의고사'
          : props.activeTabLabel;
});

const phaseMetaLabel = computed(() => {
    if (props.isCountingDown) return '시작 전';
    return props.isBreak ? props.currentPhase?.name || '인터벌' : props.currentStudyNum + ' / ' + props.studyTotal;
});

const actionLabel = computed(() => {
    if (props.isCountingDown) return '취소';
    if (!props.started) return '시작';
    return props.running ? '일시정지' : '계속';
});

const questionButtons = computed(() => Array.from({ length: 20 }, (_, index) => index + 1));
const currentQuestion = ref(1);
const memoText = ref('');
const calcDisplay = ref('');
const answerChoices = [1, 2, 3, 4, 5];
const selectedAnswer = ref(null);
const answerMap = ref({});
const calculatorKeys = ['7', '8', '9', '/', '4', '5', '6', '*', '1', '2', '3', '-', '0', '.', '=', '+', 'C', 'DEL'];
const linkareerUrl = 'https://cbt.linkareer.com/exam/detail/1231';

const recentAnswers = computed(() =>
    Object.entries(answerMap.value)
        .map(([question, choice]) => ({ question: Number(question), choice }))
        .sort((a, b) => b.question - a.question)
        .slice(0, 5)
);

watch(currentQuestion, (value) => {
    selectedAnswer.value = answerMap.value[value] ?? null;
});

function selectAnswer(choice) {
    selectedAnswer.value = choice;
    answerMap.value = { ...answerMap.value, [currentQuestion.value]: choice };
}

function handleNext() {
    if (!props.started) {
        emit('start');
        return;
    }

    if (selectedAnswer.value != null) {
        answerMap.value = { ...answerMap.value, [currentQuestion.value]: selectedAnswer.value };
    }

    currentQuestion.value = Math.min(currentQuestion.value + 1, questionButtons.value.length);
    emit('skip');
}

function getStepState(item, index) {
    if (item.type === 'countdown') {
        if (props.isCountingDown) return 'active';
        return props.started ? 'done' : 'idle';
    }
    if (item.virtual) return 'idle';
    return props.stepStatus(props.startDelayEnabled && props.startDelaySeconds > 0 ? index - 1 : index);
}

function shouldShowStepLabel(item) {
    return (
        item.type === 'countdown' ||
        item.type === 'subject' ||
        item.showLabel ||
        (props.activeTabId !== 'skct' && item.type === 'break')
    );
}

function getStepLabel(item) {
    if (item.type === 'countdown') return item.name;
    if (item.type === 'subject') return item.name;
    if (item.showLabel || (props.activeTabId !== 'skct' && item.type === 'break')) return item.name;
    return '';
}

function handleCalculatorKey(key) {
    if (key === 'C') {
        calcDisplay.value = '';
        return;
    }

    if (key === 'DEL') {
        calcDisplay.value = calcDisplay.value.slice(0, -1);
        return;
    }

    if (key === '=') {
        if (!calcDisplay.value) return;
        if (!/^[\d+\-*/.() ]+$/.test(calcDisplay.value)) return;

        try {
            const result = Function(`"use strict"; return (${calcDisplay.value})`)();
            calcDisplay.value = Number.isFinite(result) ? String(result) : '오류';
        } catch {
            calcDisplay.value = '오류';
        }
        return;
    }

    calcDisplay.value = calcDisplay.value === '오류' ? key : calcDisplay.value + key;
}

const emit = defineEmits(['reset', 'skip', 'start']);
</script>
