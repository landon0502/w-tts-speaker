<template>
    <view class="content">
        <image class="logo" src="/static/logo.png"></image>
        <view class="text-area">
            <text class="title">{{ title }}</text>
        </view>

        <!-- TTS 控制面板 -->
        <view class="tts-panel">
            <!-- 状态显示 -->
            <view class="status-bar">
                <text class="status-label">状态：</text>
                <text class="status-value" :class="statusClass">{{ statusText }}</text>
            </view>

            <!-- 语言选择 -->
            <view class="lang-selector">
                <text class="label">语言：</text>
                <view class="radio-group">
                    <label class="radio-item" @click="language = 'ZH'">
                        <view class="radio-circle" :class="{ active: language === 'ZH' }"></view>
                        <text>中文</text>
                    </label>
                    <label class="radio-item" @click="language = 'EN'">
                        <view class="radio-circle" :class="{ active: language === 'EN' }"></view>
                        <text>English</text>
                    </label>
                </view>
            </view>

            <!-- 输入区域 -->
            <view class="input-area">
                <text class="label">播报文本：</text>
                <textarea
                    class="text-input"
                    v-model="speakText"
                    placeholder="请输入需要播报的文字..."
                    :maxlength="200"
                />
            </view>

            <!-- 语速控制 -->
            <view class="rate-control">
                <view class="rate-header">
                    <text class="label">语速：</text>
                    <text class="rate-value">{{ speechRate.toFixed(1) }}x</text>
                </view>
                <slider
                    class="rate-slider"
                    :min="0.5"
                    :max="2"
                    :step="0.1"
                    :value="speechRate"
                    activeColor="#007aff"
                    @change="onRateChange"
                />
            </view>

            <!-- 静音模式行为（仅 iOS 生效） -->
            <view class="always-play-control">
                <text class="label">静音也出声：</text>
                <switch :checked="alwaysPlay" @change="onAlwaysPlayChange" />
            </view>

            <!-- 操作按钮 -->
            <view class="button-group">
                <button class="btn btn-init" @click="initSpeaker" :disabled="isInited">
                    {{ isInited ? '已初始化' : '初始化引擎' }}
                </button>
                <button class="btn btn-speak" @click="doSpeak" :disabled="!isInited || isSpeaking">
                    {{ isSpeaking ? '播报中...' : '开始播报' }}
                </button>
                <button class="btn btn-stop" @click="doStop" :disabled="!isSpeaking">
                    停止播报
                </button>
            </view>
        </view>
    </view>
</template>

<script>
    import { TtsSpeaker } from '@/uni_modules/w-tts-speaker';

    export default {
        data() {
            return {
                title: 'w-tts-speaker 示例',
                language: 'ZH',
                speakText: '你好，欢迎使用 TTS 语音播报插件！',
                speechRate: 1,
                alwaysPlay: false,
                statusText: '未初始化',
                isInited: false,
                isSpeaking: false,
                speaker: null,
                statusClass: 'status-default'
            }
        },
        methods: {
            /**
             * 语速滑杆变化：实时调整默认语速
             */
            onRateChange(e) {
                this.speechRate = e.detail.value;
                if (this.speaker) {
                    this.speaker.setSpeechRate(this.speechRate);
                }
            },

            /**
             * 静音也出声开关（仅 iOS 生效）：需重新初始化引擎应用
             */
            onAlwaysPlayChange(e) {
                this.alwaysPlay = e.detail.value;
                if (this.isInited) {
                    this.isInited = false;
                    this.statusText = '配置已变更，请重新初始化';
                    this.statusClass = 'status-default';
                }
            },

            /**
             * 初始化 TTS 引擎
             */
            initSpeaker() {
                this.statusText = '正在初始化...';
                this.statusClass = 'status-loading';

                this.speaker = new TtsSpeaker({
                    language: this.language,
                    speechRate: this.speechRate,
                    alwaysPlay: this.alwaysPlay,
                    callback: (res) => {
                        if (res.success === 0) {
                            this.isInited = true;
                            this.statusText = res.message;
                            this.statusClass = 'status-success';
                            uni.showToast({
                                title: '引擎初始化成功',
                                icon: 'success'
                            });
                        } else {
                            this.isInited = false;
                            this.statusText = res.message;
                            this.statusClass = 'status-error';
                            uni.showToast({
                                title: '初始化失败: ' + res.message,
                                icon: 'error'
                            });
                        }
                    }
                });
            },

            /**
             * 开始播报
             */
            async doSpeak() {
                if (!this.speaker || !this.isInited) {
                    uni.showToast({ title: '请先初始化引擎', icon: 'none' });
                    return;
                }
                if (!this.speakText.trim()) {
                    uni.showToast({ title: '请输入播报文本', icon: 'none' });
                    return;
                }

                this.isSpeaking = true;
                this.statusText = '正在播报...';
                this.statusClass = 'status-speaking';

                try {
                    await this.speaker.speechMessage(this.speakText.trim());
                    this.isSpeaking = false;
                    this.statusText = '播报完成';
                    this.statusClass = 'status-success';
                } catch (error) {
                    this.isSpeaking = false;
                    this.statusText = '播报出错';
                    this.statusClass = 'status-error';
                    console.error('播报异常:', error);
                }
            },

            /**
             * 停止播报
             */
            doStop() {
                if (this.speaker) {
                    this.speaker.stopSpeech();
                    this.isSpeaking = false;
                    this.statusText = '已停止';
                    this.statusClass = 'status-default';
                    uni.showToast({ title: '播报已停止', icon: 'none' });
                }
            }
        },
        onUnload() {
            // 页面卸载时停止播报
            if (this.speaker) {
                this.speaker.stopSpeech();
            }
        }
    }
</script>

<style>
    .content {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;
        padding: 20rpx;
        min-height: 100vh;
    }

    .logo {
        height: 120rpx;
        width: 120rpx;
        margin-top: 40rpx;
        margin-bottom: 20rpx;
    }

    .text-area {
        display: flex;
        justify-content: center;
        margin-bottom: 40rpx;
    }

    .title {
        font-size: 36rpx;
        color: #333;
        font-weight: bold;
    }

    /* TTS 控制面板 */
    .tts-panel {
        width: 100%;
        max-width: 650rpx;
        background: #fff;
        border-radius: 16rpx;
        padding: 30rpx;
        box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.08);
    }

    /* 状态栏 */
    .status-bar {
        display: flex;
        align-items: center;
        padding: 16rpx 20rpx;
        background: #f5f5f5;
        border-radius: 10rpx;
        margin-bottom: 24rpx;
    }

    .status-label {
        font-size: 28rpx;
        color: #666;
    }

    .status-value {
        font-size: 28rpx;
        font-weight: 500;
        margin-left: 10rpx;
    }

    .status-default { color: #999; }
    .status-loading { color: #f0ad4e; }
    .status-success { color: #4cd964; }
    .status-error { color: #dd524d; }
    .status-speaking { color: #007aff; }

    /* 语言选择 */
    .lang-selector {
        display: flex;
        align-items: center;
        margin-bottom: 24rpx;
    }

    .label {
        font-size: 28rpx;
        color: #333;
        margin-right: 20rpx;
        min-width: 120rpx;
    }

    .radio-group {
        display: flex;
        gap: 30rpx;
    }

    .radio-item {
        display: flex;
        align-items: center;
        font-size: 28rpx;
        color: #333;
    }

    .radio-circle {
        width: 32rpx;
        height: 32rpx;
        border-radius: 50%;
        border: 3rpx solid #ccc;
        margin-right: 10rpx;
        transition: all 0.2s;
    }

    .radio-circle.active {
        border-color: #007aff;
        background: #007aff;
        box-shadow: inset 0 0 0 4rpx #fff;
    }

    /* 输入区域 */
    .input-area {
        margin-bottom: 30rpx;
    }

    .text-input {
        width: 100%;
        height: 150rpx;
        border: 2rpx solid #e0e0e0;
        border-radius: 10rpx;
        padding: 16rpx;
        font-size: 28rpx;
        color: #333;
        background: #fafafa;
        box-sizing: border-box;
        margin-top: 10rpx;
    }

    /* 语速控制 */
    .rate-control {
        margin-bottom: 30rpx;
    }

    .rate-header {
        display: flex;
        align-items: center;
        margin-bottom: 10rpx;
    }

    .rate-value {
        font-size: 28rpx;
        color: #007aff;
        font-weight: 600;
    }

    .rate-slider {
        margin-top: 10rpx;
    }

    /* 静音模式行为 */
    .always-play-control {
        display: flex;
        align-items: center;
        margin-bottom: 30rpx;
    }

    /* 按钮组 */
    .button-group {
        display: flex;
        flex-direction: column;
        gap: 16rpx;
    }

    .btn {
        width: 100%;
        height: 80rpx;
        line-height: 80rpx;
        text-align: center;
        border-radius: 40rpx;
        font-size: 30rpx;
        font-weight: 500;
        color: #fff;
        border: none;
        transition: opacity 0.2s;
    }

    .btn[disabled] {
        opacity: 0.4;
    }

    .btn-init {
        background: linear-gradient(135deg, #667eea, #764ba2);
    }

    .btn-speak {
        background: linear-gradient(135deg, #4cd964, #5ac8fa);
    }

    .btn-stop {
        background: linear-gradient(135deg, #ff9500, #ff5e3a);
    }
</style>
