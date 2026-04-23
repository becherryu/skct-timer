<template>
    <div class="top-bar">
        <div class="top-actions">
            <button class="btn-icon" data-tooltip="설정 열기" @click="$emit('open-config')" aria-label="설정 열기">
                <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M6.5 1.5h3l.5 1.5a4.5 4.5 0 0 1 1.06.62l1.54-.46 1.5 2.6-1.2 1.06a4.6 4.6 0 0 1 0 1.36l1.2 1.06-1.5 2.6-1.54-.46A4.5 4.5 0 0 1 10 12.02l-.5 1.48h-3l-.5-1.48a4.5 4.5 0 0 1-1.06-.62l-1.54.46-1.5-2.6 1.2-1.06a4.6 4.6 0 0 1 0-1.36L1.9 5.78l1.5-2.6 1.54.46A4.5 4.5 0 0 1 6 2.98L6.5 1.5z"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linejoin="round"
                    />
                    <circle cx="8" cy="8" r="2" stroke="currentColor" stroke-width="1.2" />
                </svg>
            </button>
            <button
                class="btn-icon"
                :data-tooltip="isMuted ? '소리 켜기' : '소리 끄기'"
                :aria-label="isMuted ? '소리 켜기' : '소리 끄기'"
                @click="$emit('toggle-muted')"
            >
                <svg v-if="!isMuted" width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M2 6.5h2.4L7.8 4v8L4.4 9.5H2v-3z"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linejoin="round"
                    />
                    <path
                        d="M10.4 5.2a3.8 3.8 0 0 1 0 5.6M12.2 3.6a6.2 6.2 0 0 1 0 8.8"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                    />
                </svg>
                <svg v-else width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M2 6.5h2.4L7.8 4v8L4.4 9.5H2v-3z"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linejoin="round"
                    />
                    <path
                        d="M10.5 6l3 4M13.5 6l-3 4"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                    />
                </svg>
            </button>
            <button
                class="btn-icon"
                :class="{ active: isStartDelayEnabled }"
                :data-tooltip="isStartDelayEnabled ? '시작 카운트다운 끄기' : '시작 카운트다운 켜기'"
                :aria-label="isStartDelayEnabled ? '시작 카운트다운 끄기' : '시작 카운트다운 켜기'"
                @click="$emit('toggle-start-delay')"
            >
                <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <circle cx="8" cy="8" r="5.5" stroke="currentColor" stroke-width="1.2" />
                    <path
                        d="M8 4.6V8l2.1 1.6M5.2 1.9h5.6"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />
                </svg>
            </button>
            <button
                class="btn-icon"
                @click="isCompactView ? $emit('toggle-compact-view') : $emit('open-compact-window')"
                :data-tooltip="isCompactView ? '기본 화면으로 이동' : '작은 창 열기'"
                :aria-label="isCompactView ? '기본 화면으로 이동' : '작은 창 열기'"
            >
                <svg v-if="!isCompactView" width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <rect x="2" y="2.5" width="12" height="11" rx="2" stroke="currentColor" stroke-width="1.2" />
                    <path
                        d="M9.5 2.5v11M11.2 5.2h1.4M11.2 8h1.4M11.2 10.8h1.4"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                    />
                </svg>
                <svg v-else width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M1.5 6V1.5H6M10 1.5h4.5V6M14.5 10v4.5H10M6 14.5H1.5V10"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />
                </svg>
            </button>
            <button
                class="btn-icon"
                data-tooltip="시험 모드 팝업 열기"
                aria-label="시험 모드 팝업 열기"
                @click="$emit('open-exam-popup')"
            >
                <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <rect x="1.5" y="2" width="13" height="11.5" rx="2" stroke="currentColor" stroke-width="1.2" />
                    <path
                        d="M1.5 5.2h13M4.4 7.9h4.8M4.4 10.4h2.6M10.6 7.4h2.4v3.8h-2.4z"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />
                </svg>
            </button>
            <button
                v-if="showFullscreen"
                class="btn-icon"
                :data-tooltip="isFullscreen ? '전체화면 종료' : '전체화면'"
                :aria-label="isFullscreen ? '전체화면 종료' : '전체화면'"
                @click="$emit('toggle-fullscreen')"
            >
                <svg v-if="!isFullscreen" width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M1 6V1h5M10 1h5v5M15 10v5h-5M6 15H1v-5"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />
                </svg>
                <svg v-else width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M6 1v5H1M10 1v5h5M10 15v-5h5M6 15v-5H1"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />
                </svg>
            </button>
            <button
                class="btn-icon"
                :data-tooltip="isDark ? '라이트 모드' : '다크 모드'"
                :aria-label="isDark ? '라이트 모드' : '다크 모드'"
                @click="$emit('toggle-dark')"
            >
                <svg v-if="isDark" width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <circle cx="8" cy="8" r="3.5" stroke="currentColor" stroke-width="1.2" />
                    <path
                        d="M8 1v1.5M8 13.5V15M1 8h1.5M13.5 8H15M2.93 2.93l1.06 1.06M12.01 12.01l1.06 1.06M2.93 13.07l1.06-1.06M12.01 3.99l1.06-1.06"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linecap="round"
                    />
                </svg>
                <svg v-else width="16" height="16" viewBox="0 0 16 16" fill="none">
                    <path
                        d="M13.5 9.5A5.5 5.5 0 0 1 6.5 2.5a5.5 5.5 0 1 0 7 7z"
                        stroke="currentColor"
                        stroke-width="1.2"
                        stroke-linejoin="round"
                    />
                </svg>
            </button>
        </div>
    </div>
</template>

<script setup>
defineProps({
    isCompactView: {
        type: Boolean,
        required: true,
    },
    isDark: {
        type: Boolean,
        required: true,
    },
    isFullscreen: {
        type: Boolean,
        required: true,
    },
    isMuted: {
        type: Boolean,
        required: true,
    },
    isStartDelayEnabled: {
        type: Boolean,
        required: true,
    },
    showFullscreen: {
        type: Boolean,
        required: true,
    },
});

defineEmits([
    'open-compact-window',
    'open-config',
    'open-exam-popup',
    'toggle-compact-view',
    'toggle-dark',
    'toggle-fullscreen',
    'toggle-muted',
    'toggle-start-delay',
]);
</script>
