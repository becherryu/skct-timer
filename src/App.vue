<template>
    <ExamPopupView v-if="isExamPopupView" />
    <div
        v-else
        class="page"
        :class="{ 'is-fullscreen': isFullscreen, 'is-compact-view': isCompactView }"
    >
        <div
            class="card"
            :class="{ 'is-fullscreen': isFullscreen, 'is-compact-view': isCompactView }"
        >
            <div v-if="finished" class="finished">
                <p class="finished-title">완료</p>
                <p class="finished-sub">
                    {{ activeTabId === 'skct' ? DEFAULT_SUBJECTS.length + '과목' : studyTotal + '개 루틴' }}
                    x {{ repeatCount }}회 완료
                </p>
                <button class="btn-main" @click="reset">다시 시작</button>
            </div>

            <template v-else>
                <PresetTabs
                    v-if="!isCompactView"
                    :active-tab-id="activeTabId"
                    :custom-tabs="customTabs"
                    @add="handleCreateCustomTab"
                    @remove="handleRemoveCustomTab"
                    @select="handleSelectTab"
                />

                <TimerBoard
                    :active-tab-id="activeTabId"
                    :active-tab-label="activeTabLabel"
                    :countdown-remaining="countdownRemaining"
                    :current-phase="currentPhase"
                    :current-study-num="currentStudyNum"
                    :default-time-str="defaultTimeStr"
                    :is-compact-view="isCompactView"
                    :is-exam-view="false"
                    :is-break="isBreak"
                    :is-counting-down="isCountingDown"
                    :is-warning="isWarning"
                    :next-subject-name="nextSubjectName"
                    :progress-pct="progressPct"
                    :running="running"
                    :sequence="sequence"
                    :start-delay-enabled="startDelayConfig.enabled"
                    :start-delay-seconds="startDelayConfig.sec"
                    :started="started"
                    :step-status="stepStatus"
                    :study-total="studyTotal"
                    :time-str="timeStr"
                    @reset="reset"
                    @skip="skip"
                    @start="start"
                >
                    <template #actions>
                        <AppTopBar
                            :is-compact-view="isCompactView"
                            :is-dark="isDark"
                            :is-fullscreen="isFullscreen"
                            :is-muted="isMuted"
                            :is-start-delay-enabled="startDelayConfig.enabled"
                            :show-fullscreen="showFullscreenButton"
                            @open-compact-window="openCompactWindow"
                            @open-config="openConfigModal"
                            @toggle-compact-view="toggleCompactView"
                            @toggle-dark="toggleDark"
                            @open-exam-popup="openExamPopup"
                            @toggle-fullscreen="toggleFullscreen"
                            @toggle-muted="toggleMuted"
                            @toggle-start-delay="toggleStartDelay"
                        />
                    </template>
                </TimerBoard>
            </template>
        </div>

        <ConfigModal
            :active-tab-id="activeTabId"
            :active-tab-label="activeTabLabel"
            :default-subjects="DEFAULT_SUBJECTS"
            :editor="editor"
            :selected-sound-preset="soundPreset"
            :show="showConfigModal"
            :sound-options="SOUND_OPTIONS"
            :start-delay-enabled="startDelayConfig.enabled"
            :start-delay-seconds="startDelayConfig.sec"
            @add-phase="addCustomPhase"
            @close="closeConfigModal"
            @remove-phase="removeCustomPhase"
            @save="handleApply"
            @update-field="handleEditorFieldUpdate"
            @update-phase="handleEditorPhaseUpdate"
            @update-sound="handleSoundPresetUpdate"
            @update-start-delay="handleStartDelayUpdate"
        />
    </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue';
import AppTopBar from './components/AppTopBar.vue';
import ConfigModal from './components/ConfigModal.vue';
import ExamPopupView from './components/ExamPopupView.vue';
import PresetTabs from './components/PresetTabs.vue';
import TimerBoard from './components/TimerBoard.vue';
import { useTimerPresets } from './composables/useTimerPresets.js';
import { SOUND_OPTIONS } from './soundPresets.js';
import { DEFAULT_SUBJECTS, useTimer } from './useTimer.js';

const timer = useTimer();
const presets = useTimerPresets();
const MUTED_STORAGE_KEY = 'skct-timer-muted';
const DEFAULT_VIEW = 'default';
const COMPACT_VIEW_VALUE = 'compact';
const EXAM_POPUP_VALUE = 'exam-popup';
const VIEW_PATHS = {
    [DEFAULT_VIEW]: '/',
    [COMPACT_VIEW_VALUE]: '/compact',
    [EXAM_POPUP_VALUE]: '/exam-popup',
};

const isDark = ref(false);
const isFullscreen = ref(false);
const isMuted = ref(false);
const isCompactScreen = ref(false);
const isCompactView = ref(false);
const isExamPopupView = ref(false);
const showConfigModal = ref(false);

const defaultTimeStr = computed(() => {
    const first = timer.sequence.value[0];
    if (!first) return '00:00';
    const minutes = String(Math.floor(first.duration / 60)).padStart(2, '0');
    const seconds = String(first.duration % 60).padStart(2, '0');
    return `${minutes}:${seconds}`;
});

function applyTimerSettings(settings) {
    if (settings) timer.applySettings(settings);
}

function openConfigModal() {
    showConfigModal.value = true;
}

function closeConfigModal() {
    showConfigModal.value = false;
}

function handleSelectTab(tabId) {
    applyTimerSettings(presets.selectTab(tabId));
    showConfigModal.value = false;
}

function handleCreateCustomTab() {
    applyTimerSettings(presets.createCustomPreset());
    showConfigModal.value = true;
}

function handleRemoveCustomTab(tabId) {
    const wasActive = presets.activeTabId.value === tabId;
    applyTimerSettings(presets.removeCustomPreset(tabId));
    if (wasActive) showConfigModal.value = false;
}

function handleApply() {
    applyTimerSettings(presets.saveActivePreset());
    showConfigModal.value = false;
}

function handleEditorFieldUpdate(payload) {
    presets.updateEditorField(payload.field, payload.value);
}

function handleEditorPhaseUpdate(payload) {
    presets.updateEditorPhase(payload);
}

function handleSoundPresetUpdate(nextPreset) {
    presets.updateSoundPreset(nextPreset);
    applyTimerSettings(presets.buildActiveTimerSettings());
    previewSound('bell');
}

function handleStartDelayUpdate(payload) {
    presets.updateStartDelayField(payload.field, payload.value);
    applyTimerSettings(presets.buildActiveTimerSettings());
}

function toggleMuted() {
    isMuted.value = !isMuted.value;
    setMuted(isMuted.value);
    window.localStorage.setItem(MUTED_STORAGE_KEY, String(isMuted.value));
}

function toggleStartDelay() {
    presets.updateStartDelayField('enabled', !startDelayConfig.value.enabled);
    applyTimerSettings(presets.buildActiveTimerSettings());
}

function toggleDark() {
    isDark.value = !isDark.value;
    document.documentElement.classList.toggle('dark', isDark.value);
}

function normalizePathname(pathname) {
    const cleaned = pathname.replace(/\/+$/, '');
    return cleaned || '/';
}

function readViewFromUrl() {
    const url = new URL(window.location.href);
    const pathname = normalizePathname(url.pathname);

    if (pathname === VIEW_PATHS[COMPACT_VIEW_VALUE]) return COMPACT_VIEW_VALUE;
    if (pathname === VIEW_PATHS[EXAM_POPUP_VALUE]) return EXAM_POPUP_VALUE;
    return DEFAULT_VIEW;
}

function replaceViewUrl(view) {
    const url = new URL(window.location.href);
    url.pathname = VIEW_PATHS[view ?? DEFAULT_VIEW] ?? VIEW_PATHS[DEFAULT_VIEW];
    url.search = '';
    window.history.replaceState({}, '', url);
}

async function setViewMode(nextView) {
    isCompactView.value = nextView === COMPACT_VIEW_VALUE;
    isExamPopupView.value = nextView === EXAM_POPUP_VALUE;
    replaceViewUrl(nextView ?? DEFAULT_VIEW);

    if (nextView && document.fullscreenElement) {
        try {
            await document.exitFullscreen();
        } catch {
            // ignore
        }
    }
}

function toggleCompactView() {
    setViewMode(isCompactView.value ? DEFAULT_VIEW : COMPACT_VIEW_VALUE);
}

function openExamPopup() {
    const url = new URL(window.location.href);
    url.pathname = VIEW_PATHS[EXAM_POPUP_VALUE];
    url.search = '';

    const w = Math.max(window.screen.availWidth - 16, 1100);
    const features = [
        'popup=yes',
        `width=${w}`,
        'height=70',
        'top=0',
        'left=0',
        'resizable=yes',
    ].join(',');

    const popup = window.open(url.toString(), 'skct-exam-popup', features);
    if (popup) {
        popup.focus();
        return;
    }

    setViewMode(EXAM_POPUP_VALUE);
}

function openCompactWindow() {
    const url = new URL(window.location.href);
    url.pathname = VIEW_PATHS[COMPACT_VIEW_VALUE];
    url.search = '';

    const features = [
        'popup=yes',
        'width=500',
        'height=250',
        `left=${Math.max(window.screenX + 24, 0)}`,
        `top=${Math.max(window.screenY + 24, 0)}`,
        'resizable=yes',
        'scrollbars=yes',
    ].join(',');

    const popup = window.open(url.toString(), 'skct-timer-compact', features);
    if (popup) {
        popup.focus();
        return;
    }

    setViewMode(COMPACT_VIEW_VALUE);
}

function toggleFullscreen() {
    if ((isCompactScreen.value || isCompactView.value) && !document.fullscreenElement) return;
    if (!document.fullscreenElement) document.documentElement.requestFullscreen();
    else document.exitFullscreen();
}

function onFullscreenChange() {
    isFullscreen.value = !!document.fullscreenElement;
}

function syncViewModeFromUrl() {
    const view = readViewFromUrl();
    isCompactView.value = view === COMPACT_VIEW_VALUE;
    isExamPopupView.value = view === EXAM_POPUP_VALUE;
}

function updateCompactScreen() {
    isCompactScreen.value = window.innerWidth <= 720;
}

onMounted(() => {
    syncViewModeFromUrl();
    updateCompactScreen();
    isMuted.value = window.localStorage.getItem(MUTED_STORAGE_KEY) === 'true';
    setMuted(isMuted.value);
    window.addEventListener('resize', updateCompactScreen);
    window.addEventListener('popstate', syncViewModeFromUrl);
    document.addEventListener('fullscreenchange', onFullscreenChange);
    applyTimerSettings(presets.buildActiveTimerSettings());
});

onUnmounted(() => {
    window.removeEventListener('resize', updateCompactScreen);
    window.removeEventListener('popstate', syncViewModeFromUrl);
    document.removeEventListener('fullscreenchange', onFullscreenChange);
});

const showFullscreenButton = computed(
    () => !isCompactView.value && (!isCompactScreen.value || isFullscreen.value)
);

const {
    currentPhase,
    countdownRemaining,
    currentStudyNum,
    finished,
    isBreak,
    isCountingDown,
    isWarning,
    nextSubjectName,
    progressPct,
    previewSound,
    repeatCount,
    running,
    sequence,
    skip,
    start,
    started,
    stepStatus,
    studyTotal,
    timeStr,
    reset,
    setMuted,
} = timer;

const {
    activeTabId,
    activeTabLabel,
    customTabs,
    editor,
    soundPreset,
    startDelayConfig,
    addCustomPhase,
    removeCustomPhase,
} = presets;
</script>
