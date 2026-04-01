<template>
    <div
        class="time-picker shadow-2"
        :class="[
            {
                'time-picker--no-labels': noLabels,
                'time-picker--no-slider': noSlider,
                'time-picker--slider-vertical': sliderVertical,
                'time-picker--dark': isDark,
                disabled: disabled,
            },
            textColor ? `text-${textColor}` : '',
        ]"
        tabindex="-1"
    >
        <div class="time-picker__header flex flex-center no-wrap" :class="color ? `bg-${color}` : ''">
            <div class="time-picker__header-label row items-center no-wrap" dir="ltr" tabindex="0">
                <span tabindex="0" class="cursor-pointer" @click="openMatrix('hours', true)">{{ formattedTime.hours }}</span>
                <span>:</span>
                <span tabindex="0" class="cursor-pointer" @click="openMatrix('minutes', true)">{{ formattedTime.minutes }}</span>
                <template v-if="withSeconds">
                    <span>:</span>
                    <span tabindex="0" class="cursor-pointer" @click="openMatrix('seconds', true)">{{ formattedTime.seconds }}</span>
                </template>
            </div>

            <div v-if="!format24h" class="time-picker__header-ampm column items-center no-wrap" tabindex="0">
                <div
                    v-for="period in ['AM', 'PM']"
                    :key="period"
                    class="time-picker__ampm"
                    :class="{ 'time-picker__ampm--active': currentAMPM === period, 'cursor-pointer': currentAMPM != period && !disabled }"
                    tabindex="0"
                    @click="currentAMPM != period && !disabled ? setAMPM(period) : null"
                >
                    {{ period }}
                </div>
            </div>
            <q-btn
                v-if="nowBtn && !disabled"
                :text-color="color !== 'primary' ? color : 'primary'"
                class="time-picker__now-button absolute"
                rounded
                unelevated
                @click="onClickNowButton"
            >
                <q-icon>
                    <svg viewBox="0 0 24 24">
                        <path
                            d="M12,20A8,8 0 0,0 20,12A8,8 0 0,0 12,4A8,8 0 0,0 4,12A8,8 0 0,0 12,20M12,2A10,10 0 0,1 22,12A10,10 0 0,1 12,22C6.47,22 2,17.5 2,12A10,10 0 0,1 12,2M12.5,7V12.25L17,14.92L16.25,16.15L11,13V7H12.5Z"
                        ></path>
                    </svg>
                </q-icon>
            </q-btn>
        </div>
        <div class="time-picker__main col overflow-auto">
            <div class="time-picker__content col relative-position overflow-hidden">
                <div class="time-picker__container-parent">
                    <div class="time-picker__container-child fit">
                        <q-slider
                            v-if="!noSlider && !sliderVertical"
                            v-model="sliderIndex"
                            :min="0"
                            :max="validTimes.length - 1"
                            :step="sliderComputeStep"
                            :label-value="sliderLabel"
                            snap
                            label
                            :marker-labels="sliderMarkerLabels"
                            :markers="sliderComputeMarkers"
                            switch-label-side
                            :color="color !== 'primary' && sliderColor === 'primary' ? color : sliderColor"
                            @update:model-value="onSliderChange"
                            @change="onSliderChangeFinish"
                            :disable="disabled"
                            class="time-picker__slider"
                            :dark="isDark"
                        />
                        <div class="time-picker__wheels-container">
                            <q-slider
                                v-if="!noSlider && sliderVertical"
                                v-model="sliderIndex"
                                :min="0"
                                :max="validTimes.length - 1"
                                :step="sliderComputeStep"
                                :label-value="sliderLabel"
                                snap
                                label
                                vertical
                                :marker-labels="sliderMarkerLabels"
                                :markers="sliderComputeMarkers"
                                :color="color !== 'primary' && sliderColor === 'primary' ? color : sliderColor"
                                @update:model-value="onSliderChange"
                                @change="onSliderChangeFinish"
                                :disable="disabled"
                                class="time-picker__slider"
                                :dark="isDark"
                            />
                            <div class="time-picker__wheels-content">
                                <div class="wheels">
                                    <div class="wheel-container">
                                        <q-btn
                                            class="arrow non-selectable"
                                            unelevated
                                            size="lg"
                                            data-dir="up"
                                            @mousedown="onClickArrow($event)"
                                            @touchstart="onClickArrow($event)"
                                            @contextmenu.prevent
                                        >
                                            &#9650;
                                        </q-btn>
                                        <div class="wheel" ref="hoursRef" @wheelClick="openMatrix('hours')" @pickerChange="emitValue">
                                            <div v-if="!noLabels" class="wheel--label" :class="isDark ? 'bg-grey-9' : 'bg-grey-3'">
                                                {{ labelsShort.hours }}
                                            </div>
                                            <div class="items"></div>
                                            <div class="highlight"></div>
                                        </div>
                                        <q-btn
                                            class="arrow non-selectable"
                                            unelevated
                                            size="lg"
                                            data-dir="down"
                                            @mousedown="onClickArrow($event)"
                                            @touchstart="onClickArrow($event)"
                                            @contextmenu.prevent
                                        >
                                            &#9660;
                                        </q-btn>
                                    </div>
                                    <div class="splitter">:</div>
                                    <div class="wheel-container">
                                        <q-btn
                                            class="arrow non-selectable"
                                            unelevated
                                            size="lg"
                                            data-dir="up"
                                            @mousedown="onClickArrow($event)"
                                            @touchstart="onClickArrow($event)"
                                            @contextmenu.prevent
                                        >
                                            &#9650;
                                        </q-btn>
                                        <div class="wheel" ref="minutesRef" @wheelClick="openMatrix('minutes')" @pickerChange="emitValue">
                                            <div v-if="!noLabels" class="wheel--label" :class="isDark ? 'bg-grey-9' : 'bg-grey-3'">
                                                {{ labelsShort.minutes }}
                                            </div>
                                            <div class="items"></div>
                                            <div class="highlight"></div>
                                        </div>
                                        <q-btn
                                            class="arrow non-selectable"
                                            unelevated
                                            size="lg"
                                            data-dir="down"
                                            @mousedown="onClickArrow($event)"
                                            @touchstart="onClickArrow($event)"
                                            @contextmenu.prevent
                                        >
                                            &#9660;
                                        </q-btn>
                                    </div>
                                    <template v-if="withSeconds">
                                        <div class="splitter">:</div>
                                        <div class="wheel-container">
                                            <q-btn
                                                class="arrow non-selectable"
                                                unelevated
                                                size="lg"
                                                data-dir="up"
                                                @mousedown="onClickArrow($event)"
                                                @touchstart="onClickArrow($event)"
                                                @contextmenu.prevent
                                            >
                                                &#9650;
                                            </q-btn>
                                            <div class="wheel" ref="secondsRef" @wheelClick="openMatrix('seconds')" @pickerChange="emitValue">
                                                <div v-if="!noLabels" class="wheel--label" :class="isDark ? 'bg-grey-9' : 'bg-grey-3'">
                                                    {{ labelsShort.seconds }}
                                                </div>
                                                <div class="items"></div>
                                                <div class="highlight"></div>
                                            </div>
                                            <q-btn
                                                class="arrow non-selectable"
                                                unelevated
                                                size="lg"
                                                data-dir="down"
                                                @mousedown="onClickArrow($event)"
                                                @touchstart="onClickArrow($event)"
                                                @contextmenu.prevent
                                            >
                                                &#9660;
                                            </q-btn>
                                        </div>
                                    </template>
                                </div>
                                <div v-if="!format24h" class="am-pm-container">
                                    <q-btn
                                        :color="color !== 'primary' ? color : 'primary'"
                                        v-for="period in ['AM', 'PM']"
                                        :key="period"
                                        @click="setAMPM(period)"
                                        :label="period"
                                        :outline="currentAMPM != period"
                                        unelevated
                                        :disable="disabled"
                                    />
                                </div>
                            </div>
                        </div>
                        <div v-if="matrix.visible" class="time-matrix" @click.self="closeMatrix">
                            <div class="time-matrix--container shadow-20">
                                <div class="time-matrix--label">
                                    {{ matrix.label }}
                                </div>
                                <div class="time-matrix--grid" :style="{ gridTemplateColumns: `repeat(${matrix.cols}, 1fr)` }">
                                    <q-btn
                                        v-for="val in matrix.values"
                                        :key="val"
                                        :color="matrixBtnColor(val)"
                                        :text-color="matrixBtnTextColor(val)"
                                        :class="{ 'q-btn--active': val === matrix.current }"
                                        :label="formatMatrixLabel(val, matrix.isHour)"
                                        @click="pickMatrixValue(val)"
                                        unelevated
                                    />
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
/**
 * TimePicker.vue
 * Custom wheel-based time picker component (Quasar + Vue Option API)
 * Author: Enforb
 */

import { Quasar, date } from 'quasar';

const WHEEL_ITEM_HEIGHT = 45;
const WHEEL_VISIBLE_ITEMS = 5;

/**
 * WheelPicker Class
 * Handles scrolling, snapping, drag/momentum, and click logic
 *
 * @class
 * @param {HTMLElement} el - The root element of the wheel picker.
 * @param {Array} values - The list of values to display in the picker.
 * @param {number} [pad=WHEEL_VISIBLE_ITEMS] - The number of padding items to add above and below the values.
 * @param {boolean} [isHour=false] - Whether the picker is used for selecting hours.
 * @param {boolean} [format24h=true] - Whether to use 24-hour format for hour values.
 * @param {boolean} [disabled=false] - Whether the picker is disabled.
 *
 * @property {HTMLElement} el - The root element of the picker.
 * @property {HTMLElement} itemsEl - The container element for the picker items.
 * @property {Array} values - The list of values displayed in the picker.
 * @property {boolean} disabled - Whether the picker is disabled.
 * @property {number} pad - The number of padding items.
 * @property {boolean} isHour - Whether the picker is used for hours.
 * @property {boolean} format24h - Whether to use 24-hour format.
 * @property {number} itemH - The height of each picker item.
 * @property {number} offset - The current scroll offset of the picker.
 * @property {number} velocity - The current scroll velocity.
 * @property {number} minVelocity - The minimum velocity threshold for auto-scrolling.
 * @property {number} amplitude - The amplitude of the auto-scroll animation.
 * @property {number} target - The target offset for auto-scrolling.
 * @property {number} timestamp - The timestamp of the last auto-scroll animation frame.
 * @property {number} timeConstant - The time constant for the auto-scroll animation.
 * @property {boolean} _pointerDown - Whether the pointer is currently pressed.
 * @property {number} _pointerDownY - The Y-coordinate of the pointer when pressed.
 * @property {boolean} _dragStarted - Whether a drag operation has started.
 * @property {number} _dragThreshold - The threshold for starting a drag operation.
 * @property {number} lastY - The last Y-coordinate of the pointer during dragging.
 * @property {number} lastTime - The last timestamp of the pointer during dragging.
 * @property {number|null} rafId - The ID of the current requestAnimationFrame callback.
 * @property {number} minOffset - The minimum scroll offset.
 * @property {number} maxOffset - The maximum scroll offset.
 * @property {number} count - The total number of items in the picker.
 * @property {number} valuesCount - The number of selectable values in the picker.
 *
 * @method build - Builds the DOM structure of the picker.
 * @method calculateBounds - Calculates the bounds for scrolling.
 * @method bindEvents - Binds event listeners for user interaction.
 * @method onDrag - Handles the drag operation during scrolling.
 * @method endDrag - Ends the drag operation and initiates auto-scrolling if necessary.
 * @method _autoScroll - Handles the auto-scroll animation.
 * @method snap - Snaps the picker to the nearest value.
 * @method render - Updates the visual position of the picker items.
 * @method cancelAnimation - Cancels any ongoing auto-scroll animation.
 * @method getValue - Gets the currently selected value.
 * @method setValue - Sets the picker to a specific value.
 */
class WheelPicker {
    constructor(el, values = [], pad = WHEEL_VISIBLE_ITEMS, isHour = false, format24h = true, disabled = false) {
        this.el = el;
        this.itemsEl = el.querySelector('.items');
        this.values = values;
        this.disabled = disabled;
        this.pad = pad;
        this.isHour = isHour;
        this.format24h = format24h;
        this.itemH = WHEEL_ITEM_HEIGHT;

        this.offset = 0;
        this.velocity = 0;
        this.minVelocity = 0.01;
        this.amplitude = 0;
        this.target = 0;
        this.timestamp = 0;
        this.timeConstant = 250;

        this._pointerDown = false;
        this._pointerDownY = 0;
        this._dragStarted = false;
        this._dragThreshold = 6;

        this.lastY = 0;
        this.lastTime = 0;
        this.rafId = null;

        this.build();
        this.calculateBounds();
        this.offset = 0;
        this.render();
        this.bindEvents();

        this.el.pickerInstance = this;
    }

    build() {
        this.itemsEl.innerHTML = '';
        for (let i = 0; i < this.pad; i++) {
            const d = document.createElement('div');
            d.className = 'item';
            d.textContent = '';
            this.itemsEl.appendChild(d);
        }
        for (const v of this.values) {
            const d = document.createElement('div');
            d.className = 'item';
            if (this.isHour && !this.format24h) d.textContent = v.toString();
            else d.textContent = String(v).padStart(2, '0');
            this.itemsEl.appendChild(d);
        }
        for (let i = 0; i < this.pad; i++) {
            const d = document.createElement('div');
            d.className = 'item';
            d.textContent = '';
            this.itemsEl.appendChild(d);
        }
    }

    calculateBounds() {
        this.count = this.itemsEl.children.length;
        this.valuesCount = this.values.length;
        this.minOffset = 0;
        this.maxOffset = Math.max(0, (this.valuesCount - 1) * this.itemH);
    }

    bindEvents() {
        if (this.disabled) return;
        this.el.addEventListener('pointerdown', (e) => {
            this.cancelAnimation();
            this.el.setPointerCapture?.(e.pointerId);
            this._pointerDown = true;
            this._pointerDownY = e.clientY;
            this._dragStarted = false;
            this.velocity = 0;
            this.lastTime = performance.now();
            this.lastY = e.clientY;
            this._pressStart = Date.now();
            e.preventDefault();
        });

        this.el.addEventListener('pointermove', (e) => {
            if (!this._pointerDown) return;
            const dyTotal = e.clientY - this._pointerDownY;
            if (!this._dragStarted) {
                if (Math.abs(dyTotal) < this._dragThreshold) return;
                this._dragStarted = true;
            }
            this.onDrag(e.clientY);
            e.preventDefault();
        });

        this.el.addEventListener('pointerup', (e) => {
            this.el.releasePointerCapture?.(e.pointerId);
            const pressDuration = Date.now() - this._pressStart;

            if (this._pointerDown && this._dragStarted) {
                this.endDrag();
            } else if (this._pointerDown && !this._dragStarted) {
                if (this.rafId || pressDuration >= 200) {
                    this.cancelAnimation();
                    this.snap();
                } else {
                    this.snap();
                    this.el.dispatchEvent(new CustomEvent('wheelClick', { detail: { picker: this }, bubbles: true }));
                }
            }

            this._pointerDown = false;
            this._dragStarted = false;
        });

        this.el.addEventListener('pointercancel', () => {
            if (this._dragStarted) this.endDrag();
            this._pointerDown = false;
            this._dragStarted = false;
        });

        this.el.addEventListener('dragstart', (e) => e.preventDefault());
    }

    onDrag(y) {
        const now = performance.now();
        const dy = y - this.lastY;
        const dt = Math.max(1, now - this.lastTime);
        this.offset -= dy;
        this.velocity = -dy / dt;
        if (this.offset < this.minOffset) {
            this.offset = this.minOffset;
            this.velocity = 0;
        }
        if (this.offset > this.maxOffset) {
            this.offset = this.maxOffset;
            this.velocity = 0;
        }
        this.lastY = y;
        this.lastTime = now;
        this.render();
    }

    endDrag() {
        if (Math.abs(this.velocity) > 0.01) {
            this.amplitude = 0.9 * this.velocity * this.itemH * 10;
            this.target = Math.round((this.offset + this.amplitude) / this.itemH) * this.itemH;
            if (this.target < this.minOffset) this.target = this.minOffset;
            if (this.target > this.maxOffset) this.target = this.maxOffset;
            this.amplitude = this.target - this.offset;
            this.timestamp = Date.now();
            this.rafId = requestAnimationFrame(this._autoScroll.bind(this));
        } else this.snap();
    }

    _autoScroll() {
        const elapsed = Date.now() - this.timestamp;
        const delta = this.amplitude * Math.exp(-elapsed / this.timeConstant);
        if (Math.abs(delta) > 0.5) {
            this.offset = this.target - delta;
            if (this.offset < this.minOffset) this.offset = this.minOffset;
            if (this.offset > this.maxOffset) this.offset = this.maxOffset;
            this.render();
            this.rafId = requestAnimationFrame(this._autoScroll.bind(this));
        } else {
            this.offset = this.target;
            this.snap();
        }
    }

    snap() {
        const index = Math.round(this.offset / this.itemH);
        const clampedIndex = Math.max(0, Math.min(this.valuesCount - 1, index));
        this.offset = clampedIndex * this.itemH;
        this.render();
        this.el.dispatchEvent(
            new CustomEvent('pickerChange', {
                detail: { value: this.getValue() },
                bubbles: true,
            })
        );
    }

    render() {
        this.itemsEl.style.transform = `translateY(${-this.offset}px)`;
    }
    cancelAnimation() {
        if (this.rafId) {
            cancelAnimationFrame(this.rafId);
            this.rafId = null;
        }
    }
    getValue() {
        const idx = Math.round(this.offset / this.itemH);
        return this.values[idx] ?? 0;
    }
    setValue(value) {
        const idx = this.values.indexOf(value);
        if (idx !== -1) {
            this.cancelAnimation();
            this.offset = idx * this.itemH;
            this.render();
            return true;
        }
        return false;
    }
}

/* ---------------- Vue component ---------------- */
/**
 * Vue Component: TimePicker
 */
export default {
    name: 'WheelTimePicker',
    props: {
        /** Model binding like QTime */
        modelValue: { type: [String, null, undefined], required: true },
        mask: { type: String, default: 'HH:mm' },
        defaultDate: { type: String, default: '' }, // YYYY/MM/DD
        timeFrom: { type: String, default: null }, // "HH:mm"
        timeTo: { type: String, default: null }, // "HH:mm"
        optionsFn: { type: Function, default: null },

        /** Layout */
        noLabels: { type: Boolean, default: false },
        disabled: { type: Boolean, default: false },
        nowBtn: { type: Boolean, default: false },
        color: { type: String, default: 'primary' },
        textColor: { type: String, default: null },
        dark: { type: Boolean, default: false },
        locale: { type: String, default: () => Quasar.lang.getLocale() || 'sk' },
        localeLabels: {
            type: Object,
            default: () => ({
                labels: null,
                labelsShort: null,
            }),
        },

        /** Hours */
        format24h: { type: Boolean, default: false },
        hourFrom: { type: Number, default: 0 },
        hourTo: { type: Number, default: 23 },
        hourOptions: { type: Array, default: null },
        hourStepMatrix: { type: Number, default: 1 },

        /** Minutes */
        minuteFrom: { type: Number, default: 0 },
        minuteTo: { type: Number, default: 59 },
        minuteOptions: { type: Array, default: null },
        minuteStep: { type: Number, default: 1 },
        minuteStepMatrix: { type: Number, default: 5 },

        /** Seconds */
        withSeconds: { type: Boolean, default: false },
        secondStep: { type: Number, default: 1 },
        secondOptions: { type: Array, default: null },
        secondStepMatrix: { type: Number, default: 5 },

        /** Slider */
        noSlider: { type: Boolean, default: false },
        sliderColor: { type: String, default: 'primary' },
        sliderVertical: { type: Boolean, default: false },
        sliderMaxMarkers: { type: Number, default: 7 },
        sliderStep: { type: Number, default: 15 },
    },
    emits: ['update:modelValue'],
    data() {
        return {
            sliderIndex: 0,
            currentHours: 0,
            currentMinutes: 0,
            currentSeconds: 0,
            validTimes: [],
            hoursPicker: null,
            minutesPicker: null,
            secondsPicker: null,
            currentAMPM: 'AM',
            matrix: { visible: false, target: null, values: [], current: null, cols: 0, isHour: false },
            debounceTimer: null,
        };
    },
    computed: {
        /**
         * Detects if dark mode is enabled.
         *
         * This method checks if the global dark mode (`this.$q.dark.isActive`)
         * or the local dark mode (`this.dark`) is active.
         *
         * @returns {boolean} - Returns `true` if dark mode is active, otherwise `false`.
         */
        isDark() {
            return this.$q.dark.isActive || this.dark;
        },

        /**
         * Determine final mask based on seconds flag.
         * Returns a user-provided mask when present; otherwise 'HH:mm:ss' if seconds are included or 'HH:mm' if not.
         * @returns {string} The effective time mask.
         */
        effectiveMask() {
            if (this.mask) return this.mask;
            return this.withSeconds ? 'HH:mm:ss' : 'HH:mm';
        },

        /**
         * Computes the label for the time slider based on the current time.
         * The label is formatted according to the specified time format (24-hour or 12-hour).
         * If `withSeconds` is true, the label includes seconds; otherwise, it only includes hours and minutes.
         *
         * @returns {string} The formatted time label for the slider.
         */
        sliderLabel() {
            const base = this.defaultDate ? date.extractDate(this.defaultDate, 'YYYY-MM-DD') : new Date();
            base.setHours(this.currentHours, this.currentMinutes, this.currentSeconds, 0);

            if (this.withSeconds) {
                return date.formatDate(base, this.format24h ? 'HH:mm:ss' : 'hh:mm:ss A');
            }
            return date.formatDate(base, this.format24h ? 'HH:mm' : 'hh:mm A');
        },

        /**
         * Computes the step size for a slider based on the provided minute options or a fallback value.
         *
         * - If `minuteOptions` is defined and contains more than one value, the step size is calculated
         *   based on the difference between the first two options.
         * - If the difference between the first two minute options is greater than or equal to the target step,
         *   the step size is set to 1.
         * - Otherwise, the step size is determined by dividing the target step by the difference, ensuring
         *   a minimum value of 1.
         * - If `minuteOptions` is not defined or contains insufficient values, the fallback `sliderStep` or
         *   a default value of 15 is used.
         *
         * @returns {number} The computed step size for the slider.
         */
        sliderComputeStep() {
            const targetStep = this.sliderStep || 15;

            if (this.minuteOptions && this.minuteOptions.length > 1) {
                const diff = this.minuteOptions[1] - this.minuteOptions[0];

                if (diff > 0) {
                    if (diff >= targetStep) {
                        return 1;
                    }
                    return Math.max(1, Math.round(targetStep / diff));
                }
            }
            return targetStep;
        },

        /**
         * Generates slider labels for a time picker component.
         *
         * This method calculates and formats labels for a slider based on valid times
         * and configuration options such as 24-hour or 12-hour format. It ensures that
         * the labels are evenly distributed and includes the last label if necessary.
         *
         * @returns {Array<Object>} An array of label objects, each containing:
         *   - `value` {number}: The index of the corresponding time in the validTimes array.
         *   - `label` {string}: The formatted time string (e.g., "14:00" or "02:00 PM").
         *
         * The method performs the following steps:
         * 1. Maps valid times to their corresponding minutes since midnight.
         * 2. Filters and gathers available hours (times with 00 minutes).
         * 3. Computes the step size for evenly distributing labels.
         * 4. Picks labels based on the computed step size and formats them using the specified time format.
         * 5. Ensures the last label is included if it is not already part of the labels.
         *
         * Dependencies:
         * - `this.validTimes`: An array of valid time objects or numbers.
         * - `this.sliderMaxMarkers`: The maximum number of markers to display on the slider.
         * - `this.format24h`: A boolean indicating whether to use 24-hour format.
         * - `date.formatDate`: A utility function for formatting date objects.
         */
        sliderMarkerLabels() {
            const times = this.validTimes.map((v) => {
                if (typeof v === 'number') return v;
                if (v && typeof v === 'object') {
                    const h = v.h ?? 0;
                    const m = v.m ?? 0;
                    return h * 60 + m;
                }
                return Number(v) || 0;
            });

            const total = times.length;
            if (!total) return [];

            const M = Math.max(1, this.sliderMaxMarkers ?? 7);
            const lastIndex = total - 1;
            const lastMinutes = times[lastIndex];
            const fmt = this.format24h ? 'HH:mm' : 'hh:mm A';

            const labels = [];
            const hours = [];

            // Gather available hours (00 minutes)
            for (let i = 0; i < total; i++) {
                if (times[i] % 60 === 0) {
                    hours.push({ idx: i, min: times[i] });
                }
            }

            const step = this.computeHourStep(hours.map((h) => h.min / 60));

            // Pick labels
            for (let i = 0; i < hours.length; i += step) {
                const h24 = Math.floor(hours[i].min / 60);
                const m = hours[i].min % 60;
                const base = new Date();
                base.setHours(h24, m, 0, 0);

                labels.push({
                    value: hours[i].idx,
                    label: date.formatDate(base, fmt),
                });
            }

            // Add last label
            if (labels[labels.length - 1]?.value !== lastIndex) {
                const h24 = Math.floor(lastMinutes / 60);
                const m = lastMinutes % 60;
                const base = new Date();
                base.setHours(h24, m, 0, 0);

                labels.push({
                    value: lastIndex,
                    label: date.formatDate(base, fmt),
                });
            }

            return labels;
        },

        /**
         * Computes the spacing between markers for the slider.
         * - If there is only one valid time, the spacing defaults to 1.
         * - Determines the maximum number of markers (`sliderMaxMarkers`) or defaults to 7.
         * - Ensures the number of markers does not exceed the available labels (`sliderMarkerLabels`).
         * - Calculates the step size based on the total number of valid times and the desired marker count.
         * - Ensures the step size is at least 1.
         * @returns {number} The computed step size for marker spacing.
         */
        sliderComputeMarkers() {
            const total = this.validTimes.length;
            if (total <= 1) return 1;
            const M = Math.max(1, this.sliderMaxMarkers ?? 7);
            const min = Math.min(M, this.sliderMarkerLabels.length);
            const step = Math.round((total - 1) / (min - 1));
            return step > 0 ? step : 1;
        },

        /**
         * Returns the formatted current time for header display.
         * The time is formatted based on the current hours, minutes, and seconds,
         * and the 24-hour format preference (`format24h`).
         *
         * @returns {Object} An object containing the formatted time:
         * - `hours`: Formatted hours (e.g., 'HH' for 24-hour format or 'hh' for 12-hour format).
         * - `minutes`: Formatted minutes (e.g., 'mm').
         * - `seconds`: Formatted seconds (e.g., 'ss').
         */
        formattedTime() {
            const d = new Date();
            d.setHours(this.currentHours);
            d.setMinutes(this.currentMinutes);
            d.setSeconds(this.currentSeconds);

            return {
                hours: date.formatDate(d, this.format24h ? 'HH' : 'hh'),
                minutes: date.formatDate(d, 'mm'),
                seconds: date.formatDate(d, 'ss'),
            };
        },

        /**
         * Returns localized labels for hours, minutes, and seconds based on the current locale.
         *
         * - If `this.localeLabels.labels` is defined, it uses the provided labels.
         * - Otherwise, it falls back to predefined labels for supported locales (`sk`, `sk-SK`, `en`, `en-US`).
         * - Defaults to Slovak (`sk`) labels if the locale is not recognized.
         *
         * @returns {Object} An object containing localized labels:
         *   - `hours`: Label for hours
         *   - `minutes`: Label for minutes
         *   - `seconds`: Label for seconds
         */
        labels() {
            if (this.localeLabels.labels) {
                return {
                    hours: this.localeLabels.labels[0],
                    minutes: this.localeLabels.labels[1],
                    seconds: this.localeLabels.labels[2],
                };
            }

            const fallback = {
                sk: ['Hodiny', 'Minúty', 'Sekundy'],
                'sk-SK': ['Hodiny', 'Minúty', 'Sekundy'],
                en: ['Hours', 'Minutes', 'Seconds'],
                'en-US': ['Hours', 'Minutes', 'Seconds'],
            };

            const l = fallback[this.locale] || fallback['sk'];
            return { hours: l[0], minutes: l[1], seconds: l[2] };
        },

        /**
         * Returns localized short labels for hours, minutes, and seconds.
         * If `localeLabels.labelsShort` is defined, it uses those values.
         * Otherwise, it falls back to predefined labels based on the `locale`.
         * Supported locales include:
         * - 'sk' and 'sk-SK': ['Hod', 'Min', 'Sek']
         * - 'en' and 'en-US': ['Hrs', 'Min', 'Sec']
         * Defaults to Slovak ('sk') labels if the locale is not recognized.
         *
         * @returns {Object} An object containing short labels:
         *                   { hours: string, minutes: string, seconds: string }
         */
        labelsShort() {
            if (this.localeLabels.labelsShort) {
                return {
                    hours: this.localeLabels.labelsShort[0],
                    minutes: this.localeLabels.labelsShort[1],
                    seconds: this.localeLabels.labelsShort[2],
                };
            }

            const fallback = {
                sk: ['Hod', 'Min', 'Sek'],
                'sk-SK': ['Hod', 'Min', 'Sek'],
                en: ['Hrs', 'Min', 'Sec'],
                'en-US': ['Hrs', 'Min', 'Sec'],
            };

            const l = fallback[this.locale] || fallback['sk'];
            return { hours: l[0], minutes: l[1], seconds: l[2] };
        },
    },
    mounted() {
        this.initPickers();
        this.$nextTick(() => {
            this.setFromModel();
        });
    },
    methods: {
        /**
         * Generates a list of values for hours, minutes, or seconds based on the provided parameters.
         *
         * @param {Array} list - An optional predefined list of values. If provided and not empty, it will be returned as is.
         * @param {number} from - The starting value for the range.
         * @param {number} to - The ending value for the range.
         * @param {number} step - The increment step between values in the range.
         * @param {string} [type='minutes'] - The type of values to generate ('hours', 'minutes', or other).
         * @param {number|null} [currentHour=null] - The current hour, used when generating minute values.
         * @returns {Array} - A list of generated values based on the specified range and type.
         *
         * The function considers the `timeFrom` and `timeTo` properties to filter the values
         * within a specific time range. If `type` is 'hours', it generates a list of hours
         * that overlap with the specified time range. If `type` is 'minutes', it generates
         * a list of minutes for the given `currentHour` that fall within the time range.
         * If no `timeFrom` or `timeTo` is provided, it generates a simple range of values.
         */
        buildValues(list, from, to, step, type = 'minutes', currentHour = null) {
            if (list && list.length) return [...list];
            if (!this.timeFrom || !this.timeTo) {
                const arr = [];
                for (let i = from; i <= to; i += step) arr.push(i);
                return arr;
            }

            const parse = (t) => {
                const [hh, mm] = t.split(':').map(Number);
                return hh * 60 + mm;
            };

            const fromTotal = parse(this.timeFrom);
            const toTotal = parse(this.timeTo);
            const arr = [];

            if (type === 'hours') {
                for (let h = from; h <= to; h++) {
                    const minTotal = h * 60;
                    const maxTotal = h * 60 + 59;
                    if (maxTotal >= fromTotal && minTotal <= toTotal) {
                        arr.push(h);
                    }
                }
            } else if (type === 'minutes' && currentHour !== null) {
                for (let m = from; m <= to; m += step) {
                    const total = currentHour * 60 + m;
                    if (total >= fromTotal && total <= toTotal) {
                        arr.push(m);
                    }
                }
            } else {
                for (let i = from; i <= to; i += step) arr.push(i);
            }

            return arr;
        },

        /**
         * Initializes the time pickers for hours, minutes, and seconds.
         * - Creates instances of `WheelPicker` for each time unit.
         * - Prepares valid time lists and synchronizes the slider index.
         *
         * Functionality:
         * - **Hours Picker**:
         *   - Supports both 24-hour and 12-hour formats.
         *   - Filters hour values based on `hourOptions` or generates them dynamically.
         *   - Applies `optionsFn` callback to validate hour values.
         * - **Minutes Picker**:
         *   - Generates minute values based on `minuteOptions` or dynamically within the range of `minuteFrom` to `minuteTo`.
         *   - Applies `optionsFn` callback to validate minute values.
         * - **Seconds Picker** (if enabled):
         *   - Generates second values based on `secondOptions` or dynamically within the range of 0 to 59.
         *   - Applies `optionsFn` callback to validate second values.
         *
         * Additional Features:
         * - Computes a list of valid times using `computeValidTimes`.
         * - Synchronizes the slider index to the closest valid time if the current time is not valid.
         */
        initPickers() {
            const to12h = (val) => {
                const h = val % 12;
                return h === 0 ? 12 : h;
            };

            // ---------------- HOURS ----------------
            let hoursVals = [];

            if (this.format24h) {
                // 24h mode
                if (this.hourOptions && this.hourOptions.length) {
                    hoursVals = [...this.hourOptions];
                } else {
                    for (let h = this.hourFrom; h <= this.hourTo; h++) {
                        const hr24 = h;
                        if (this.optionsFn && this.optionsFn(hr24, null, null) === false) continue;
                        hoursVals.push(h);
                    }
                }
            } else {
                // 12h mode
                const baseHours = [12, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11];

                if (this.hourOptions && this.hourOptions.length) {
                    const isPM = this.currentAMPM === 'PM';
                    const filtered = this.hourOptions.filter((h) => (isPM ? h >= 12 : h < 12)).map(to12h);

                    hoursVals = baseHours.filter((h) => filtered.includes(h));
                } else {
                    const isPM = this.currentAMPM === 'PM';
                    for (const h of baseHours) {
                        const hr24 = isPM ? (h % 12) + 12 : h === 12 ? 0 : h;
                        if (this.optionsFn && this.optionsFn(hr24, null, null) === false) continue;
                        hoursVals.push(h);
                    }
                }
            }

            this.hoursPicker = new WheelPicker(this.$refs.hoursRef, hoursVals, 2, true, this.format24h, this.disabled);

            // ---------------- MINUTES ----------------
            let minuteVals = [];
            if (this.minuteOptions && this.minuteOptions.length) {
                minuteVals = [...this.minuteOptions];
            } else {
                const currentHour = this.hoursPicker?.getValue() ?? null;
                const hr24 = this.format24h ? currentHour : this.currentAMPM === 'PM' ? (currentHour % 12) + 12 : currentHour === 12 ? 0 : currentHour;

                for (let m = this.minuteFrom; m <= this.minuteTo; m += this.minuteStep) {
                    if (this.optionsFn && this.optionsFn(hr24, m, null) === false) continue;
                    minuteVals.push(m);
                }
            }

            this.minutesPicker = new WheelPicker(this.$refs.minutesRef, minuteVals, 2, false, this.format24h, this.disabled);

            // ---------------- SECONDS ----------------
            if (this.withSeconds) {
                let secVals = [];
                if (this.secondOptions && this.secondOptions.length) {
                    secVals = [...this.secondOptions];
                } else {
                    const currentHour = this.hoursPicker?.getValue() ?? null;
                    const hr24 = this.format24h ? currentHour : this.currentAMPM === 'PM' ? (currentHour % 12) + 12 : currentHour === 12 ? 0 : currentHour;

                    const min = this.minutesPicker?.getValue() ?? null;

                    for (let s = 0; s <= 59; s += this.secondStep) {
                        if (this.optionsFn && this.optionsFn(hr24, min, s) === false) continue;
                        secVals.push(s);
                    }
                }

                this.secondsPicker = new WheelPicker(this.$refs.secondsRef, secVals, 2, false, this.format24h, this.disabled);
            }

            // ---------------- VALID TIMES + SLIDER SYNC ----------------
            this.validTimes = this.computeValidTimes();

            const { hours, minutes } = this.getCurrentHMS();
            const current = hours * 60 + minutes;
            let idx = this.validTimes.indexOf(current);

            if (idx === -1) {
                // Find closest valid value if not found
                let minDiff = Infinity;
                let closestIdx = 0;
                this.validTimes.forEach((val, i) => {
                    const diff = Math.abs(val - current);
                    if (diff < minDiff) {
                        minDiff = diff;
                        closestIdx = i;
                    }
                });
                idx = closestIdx;
            }

            this.sliderIndex = idx;
        },

        /**
         * Parses and applies the value from the v-model binding to the component's internal state.
         *
         * - If the `modelValue` is empty or not a string:
         *   - Resets the internal time values (`currentHours`, `currentMinutes`, `currentSeconds`, `currentAMPM`).
         *   - Adjusts the hour format for 12-hour mode if `format24h` is false.
         *   - Updates the pickers (`hoursPicker`, `minutesPicker`, `secondsPicker`) with the reset values.
         *   - Synchronizes the slider index with the closest valid time.
         *
         * - If the `modelValue` is a valid string:
         *   - Attempts to parse the value using the provided `mask` or fallback formats (`HH:mm:ss`, `HH:mm`, `hh:mm A`, `hh:mm:ss A`).
         *   - Updates the internal time values (`currentHours`, `currentMinutes`, `currentSeconds`) based on the parsed result.
         *   - Adjusts the hour format and AM/PM indicator for 12-hour mode if `format24h` is false.
         *   - Updates the pickers (`hoursPicker`, `minutesPicker`, `secondsPicker`) with the parsed values.
         *   - Synchronizes the slider index with the closest valid time.
         *
         * Notes:
         * - The `validTimes` array is used to determine the closest valid time for the slider index.
         * - The `withSeconds` flag controls whether seconds are included in the picker updates.
         */
        setFromModel() {
            let value = this.modelValue;
            if (!value || typeof value !== 'string') {
                // Reset when model is empty
                this.currentHours = null;
                this.currentMinutes = 0;
                this.currentSeconds = null;
                this.currentAMPM = this.format24h ? null : 'AM';

                let h = this.currentHours;
                let m = this.currentMinutes;
                let s = this.currentSeconds;

                if (!this.format24h) {
                    h = h % 12;
                    if (h === 0) h = 12;
                }

                this.hoursPicker?.setValue(h);
                this.minutesPicker?.setValue(m);
                if (this.withSeconds && this.secondsPicker) {
                    this.secondsPicker.setValue(s);
                }

                // Sync slider index
                const currentMinutes = this.currentHours * 60 + this.currentMinutes;
                this.sliderIndex = this.validTimes.indexOf(currentMinutes);
                if (this.sliderIndex === -1 && this.validTimes.length) {
                    this.sliderIndex = 0;
                }

                return;
            }

            // Try parsing according to mask
            let parsed = date.extractDate(value, this.mask);

            // Fallback to common formats
            if (!parsed) {
                const tryMasks = ['HH:mm:ss', 'HH:mm', 'hh:mm A', 'hh:mm:ss A'];
                for (const m of tryMasks) {
                    parsed = date.extractDate(value, m);
                    if (parsed) break;
                }
            }

            if (!parsed) return;

            let h = parsed.getHours();
            let m = parsed.getMinutes();
            let s = parsed.getSeconds();

            // Store values (in 24h format for slider)
            this.currentHours = h;
            this.currentMinutes = m;
            this.currentSeconds = s;

            // Adjust for 12h format
            if (!this.format24h) {
                this.currentAMPM = h >= 12 ? 'PM' : 'AM';
                h = h % 12;
                if (h === 0) h = 12;
            }

            this.hoursPicker?.setValue(h);
            this.minutesPicker?.setValue(m);
            if (this.withSeconds && this.secondsPicker) {
                this.secondsPicker.setValue(s);
            }

            // Sync slider index
            const currentMinutes = this.currentHours * 60 + this.currentMinutes;
            let idx = this.validTimes.indexOf(currentMinutes);
            if (idx === -1 && this.validTimes.length) {
                let minDiff = Infinity;
                let closestIdx = 0;
                this.validTimes.forEach((val, i) => {
                    const diff = Math.abs(val - currentMinutes);
                    if (diff < minDiff) {
                        minDiff = diff;
                        closestIdx = i;
                    }
                });
                idx = closestIdx;
            }
            this.sliderIndex = idx;
        },

        /**
         * Emits the current picker value to the v-model.
         *
         * This method retrieves the selected hours, minutes, and seconds from the respective pickers.
         * It adjusts the hour value based on the 12-hour or 24-hour format and updates the internal
         * state for hours, minutes, and seconds. Additionally, it calculates the closest valid time
         * index from the `validTimes` array and updates the slider index accordingly.
         *
         * Finally, it formats the selected time using the specified mask or a default format ('HH:mm')
         * and emits the formatted value via the `update:modelValue` event.
         */
        emitValue() {
            let h = this.hoursPicker ? this.hoursPicker.getValue() : 0;
            let m = this.minutesPicker ? this.minutesPicker.getValue() : 0;
            let s = this.secondsPicker ? this.secondsPicker.getValue() : 0;

            if (!this.format24h) {
                if (this.currentAMPM === 'PM' && h < 12) h += 12;
                if (this.currentAMPM === 'AM' && h === 12) h = 0;
            }

            this.currentHours = h;
            this.currentMinutes = m;
            this.currentSeconds = s;

            const currentMinutes = h * 60 + m;
            let idx = this.validTimes.indexOf(currentMinutes);
            if (idx === -1) {
                let minDiff = Infinity;
                let closestIdx = 0;
                this.validTimes.forEach((val, i) => {
                    const diff = Math.abs(val - currentMinutes);
                    if (diff < minDiff) {
                        minDiff = diff;
                        closestIdx = i;
                    }
                });
                idx = closestIdx;
            }
            this.sliderIndex = idx;

            const base = this.defaultDate ? date.extractDate(this.defaultDate, 'YYYY-MM-DD') : new Date();
            base.setHours(h, m, s, 0);

            const formatted = date.formatDate(base, this.mask || 'HH:mm');
            this.$emit('update:modelValue', formatted);
        },

        /**
         * Updates the AM/PM period and reinitializes the time pickers accordingly.
         *
         * This method sets the current AM/PM period, closes the matrix if it is visible,
         * and reinitializes the hour, minute, and second pickers to reflect the new period.
         * It ensures that the previously selected values are retained if possible.
         *
         * @param {string} period - The AM/PM period to set ('AM' or 'PM').
         */
        setAMPM(period) {
            this.currentAMPM = period;

            if (this.matrix.visible) {
                this.closeMatrix();
            }

            const oldHour = this.hoursPicker?.getValue() ?? null;
            const oldMinute = this.minutesPicker?.getValue() ?? null;
            const oldSecond = this.secondsPicker?.getValue() ?? null;

            this.initPickers();

            if (oldHour !== null) {
                this.hoursPicker.setValue(oldHour);
            }

            let hr24 = this.hoursPicker?.getValue() ?? null;
            if (!this.format24h && hr24 !== null) {
                hr24 = this.currentAMPM === 'PM' ? (hr24 % 12) + 12 : hr24 === 12 ? 0 : hr24;
            }

            if (this.minutesPicker && oldMinute !== null) {
                if (this.minutesPicker.values.includes(oldMinute)) {
                    this.minutesPicker.setValue(oldMinute);
                } else {
                    this.minutesPicker.setValue(this.minutesPicker.values[0]);
                }
            }

            if (this.secondsPicker && oldSecond !== null) {
                if (this.secondsPicker.values.includes(oldSecond)) {
                    this.secondsPicker.setValue(oldSecond);
                } else {
                    this.secondsPicker.setValue(this.secondsPicker.values[0]);
                }
            }
            this.emitValue();
        },

        /**
         * Formats the labels for the time matrix.
         *
         * @param {number} val - The value to be formatted (hour or minute).
         * @param {boolean} isHour - Indicates if the value represents an hour.
         * @returns {string} - The formatted label. If `isHour` is true and
         *                     `format24h` is false, the value is returned as is.
         *                     Otherwise, the value is padded to ensure a two-digit format.
         */
        formatMatrixLabel(val, isHour) {
            if (isHour && !this.format24h) return val.toString();
            return String(val).padStart(2, '0');
        },

        /**
         * Opens a matrix (grid) overlay for fast selection of hours, minutes, or seconds.
         *
         * @param {string} target - The target picker to open ('hours', 'minutes', or 'seconds').
         * @param {boolean} [fromHeader=false] - Indicates if the matrix is opened from the header.
         *
         * The method dynamically configures the matrix based on the target picker:
         * - For 'hours', it considers 24-hour or 12-hour format and optional hour options.
         * - For 'minutes' and 'seconds', it uses the provided options or generates values based on step and range.
         *
         * The matrix is displayed with calculated columns and includes the current value, label, and visibility status.
         * Adds an event listener for the 'Escape' key to handle closing the matrix.
         */
        openMatrix(target, fromHeader = false) {
            if (this.disabled) return;
            let picker = null;
            let from = 0;
            let to = 59;
            let step = 1;

            document.addEventListener('keydown', this._handleEsc);

            if (target === 'hours') {
                picker = this.hoursPicker;

                if (this.hourOptions && this.hourOptions.length) {
                    const isPM = this.currentAMPM === 'PM';
                    const values = this.hourOptions.filter((h) => (isPM ? h >= 12 : h < 12)).map((h) => (this.format24h ? h : h % 12 === 0 ? 12 : h % 12));

                    this.matrix = {
                        visible: true,
                        target,
                        values,
                        current: picker.getValue(),
                        cols: Math.ceil(Math.sqrt(values.length)),
                        isHour: true,
                        label: 'Hours',
                        fromHeader: fromHeader,
                    };
                    return;
                }

                if (this.format24h) {
                    from = this.hourFrom;
                    to = this.hourTo;
                    step = Math.max(1, this.hourStepMatrix);
                } else {
                    const values = [12, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11];
                    this.matrix = {
                        visible: true,
                        target,
                        values,
                        current: picker.getValue(),
                        cols: Math.ceil(Math.sqrt(values.length)),
                        isHour: true,
                        label: 'Hours',
                        fromHeader: fromHeader,
                    };
                    return;
                }
            } else if (target === 'minutes') {
                picker = this.minutesPicker;

                if (this.minuteOptions && this.minuteOptions.length) {
                    const values = [...this.minuteOptions];
                    this.matrix = {
                        visible: true,
                        target,
                        values,
                        current: picker.getValue(),
                        cols: Math.ceil(Math.sqrt(values.length)),
                        isHour: false,
                        label: 'Minutes',
                        fromHeader: fromHeader,
                    };
                    return;
                }

                from = this.minuteFrom;
                to = this.minuteTo;
                step = Math.max(this.minuteStep, this.minuteStepMatrix);
            } else if (target === 'seconds') {
                picker = this.secondsPicker;

                if (this.secondOptions && this.secondOptions.length) {
                    const values = [...this.secondOptions]; // 🔥 len tieto
                    this.matrix = {
                        visible: true,
                        target,
                        values,
                        current: picker.getValue(),
                        cols: Math.ceil(Math.sqrt(values.length)),
                        isHour: false,
                        label: 'Seconds',
                        fromHeader: fromHeader,
                    };
                    return;
                }

                from = 0;
                to = 59;
                step = Math.max(this.secondStep, this.secondStepMatrix);
            }

            if (!picker) return;

            const values = [];
            for (let i = from; i <= to; i += step) {
                values.push(i);
            }
            const cols = Math.ceil(Math.sqrt(values.length));

            this.matrix = {
                visible: true,
                target,
                values,
                current: picker.getValue(),
                cols,
                isHour: target === 'hours',
                label: target === 'hours' ? this.labels.hours : target === 'minutes' ? this.labels.minutes : this.labels.seconds,
                fromHeader: fromHeader,
            };
        },

        /**
         * Closes the matrix overlay for the time picker.
         * Determines the target picker (hours, minutes, or seconds) and snaps it to the nearest value.
         * Hides the matrix overlay and removes the 'keydown' event listener for handling the Escape key.
         */
        closeMatrix() {
            let picker = null;
            if (this.matrix.target === 'hours') picker = this.hoursPicker;
            if (this.matrix.target === 'minutes') picker = this.minutesPicker;
            if (this.matrix.target === 'seconds') picker = this.secondsPicker;

            if (picker) picker.snap();
            this.matrix.visible = false;
            document.removeEventListener('keydown', this._handleEsc);
        },

        /**
         * Handles the 'Escape' key press event to close the matrix.
         * This method checks if the pressed key is 'Escape' and triggers
         * the `closeMatrix` method to close the matrix.
         *
         * @param {KeyboardEvent} event - The keyboard event triggered by the user.
         */
        _handleEsc(event) {
            if (event.key === 'Escape') {
                this.closeMatrix();
            }
        },

        /**
         * Applies the selected value from the matrix grid to the appropriate picker
         * (hours, minutes, or seconds) based on the current target. Emits the updated
         * value and handles navigation between matrix grids if opened from the header.
         *
         * @param {number|string} val - The value selected from the matrix grid.
         *
         * Behavior:
         * - Determines the target picker (hours, minutes, or seconds) based on the
         *   `matrix.target` property and sets its value.
         * - Emits the updated value using `emitValue()`.
         * - If the matrix was opened from the header (`matrix.fromHeader`), it
         *   automatically navigates to the next part (minutes or seconds) if applicable.
         * - Closes the matrix if no further navigation is required.
         */
        pickMatrixValue(val) {
            let picker = null;
            if (this.matrix.target === 'hours') picker = this.hoursPicker;
            else if (this.matrix.target === 'minutes') picker = this.minutesPicker;
            else if (this.matrix.target === 'seconds') picker = this.secondsPicker;

            if (!picker) return;
            picker.setValue(val);
            this.emitValue();

            // If opened from header, continue to next part automatically
            if (this.matrix.fromHeader && ((this.withSeconds && this.matrix.target !== 'seconds') || (!this.withSeconds && this.matrix.target !== 'minutes'))) {
                if (this.matrix.target === 'hours') {
                    this.openMatrix('minutes', true);
                } else if (this.matrix.target === 'minutes' && this.withSeconds) {
                    this.openMatrix('seconds', true);
                }
            } else {
                this.closeMatrix();
            }
        },

        /**
         * Handles the logic for UP/DOWN arrow button interactions, including both click and hold actions.
         *
         * @param {Event} e - The event object triggered by the arrow button interaction.
         *
         * Behavior:
         * - If the component is disabled, the function exits early.
         * - Determines the associated picker instance and its values.
         * - Supports 12-hour and 24-hour formats for hour selection.
         * - Implements single-step and continuous-step logic for incrementing or decrementing values.
         * - Starts a timeout for detecting hold actions, followed by an interval for continuous stepping.
         * - Stops the stepping process when the mouse or touch interaction ends.
         */
        onClickArrow(e) {
            if (this.disabled) return;
            const arrow = e.currentTarget;
            let intervalId = null;
            let timeoutId = null;
            let isHolding = false;

            const wheel = arrow.parentElement.querySelector('.wheel');
            const picker = wheel.pickerInstance;
            if (!picker) return;

            const is12hHours = !this.format24h && picker === this.hoursPicker;
            const hourValues = is12hHours ? [12, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11] : null;

            const singleStep = () => {
                const vals = hourValues || picker.values;
                let val = picker.getValue();
                let idx = vals.indexOf(val);

                if (arrow.dataset.dir === 'up') {
                    if (idx > 0) idx -= 1;
                    else if (!isHolding) idx = vals.length - 1;
                } else {
                    if (idx < vals.length - 1) idx += 1;
                    else if (!isHolding) idx = 0;
                }
                picker.setValue(vals[idx]);
                this.emitValue();
            };

            const startStep = () => {
                isHolding = false;
                singleStep(); // first quick click
                timeoutId = setTimeout(() => {
                    isHolding = true;
                    intervalId = setInterval(singleStep, 70);
                }, 500);
            };

            const stopStep = () => {
                clearTimeout(timeoutId);
                clearInterval(intervalId);
                isHolding = false;
                document.removeEventListener('mouseup', stopStep);
                document.removeEventListener('mouseleave', stopStep);
                document.removeEventListener('touchend', stopStep);
            };

            startStep();
            document.addEventListener('mouseup', stopStep);
            document.addEventListener('mouseleave', stopStep);
            document.addEventListener('touchend', stopStep);
        },

        /**
         * Generates all valid combinations of hours and minutes for the slider.
         * Iterates through each hour (0-23) and minute (0-59), and checks if the
         * combination is allowed based on the provided options and filters.
         *
         * - If `optionsFn` is defined, it is used to determine if a specific
         *   hour-minute-second combination is allowed.
         * - Filters out hours not included in `hourOptions` (if defined).
         * - Filters out minutes not included in `minuteOptions` (if defined).
         *
         * @returns {Array<number>} An array of valid time combinations, where
         * each time is represented as the total number of minutes since midnight.
         */
        computeValidTimes() {
            const arr = [];
            for (let h = 0; h < 24; h++) {
                for (let m = 0; m < 60; m++) {
                    const sec = 0;
                    const allow = this.optionsFn ? this.optionsFn(h, m, sec) : true;
                    if (allow !== false) {
                        if (this.hourOptions && !this.hourOptions.includes(h)) continue;
                        if (this.minuteOptions && !this.minuteOptions.includes(m)) continue;
                        arr.push(h * 60 + m);
                    }
                }
            }
            return arr;
        },

        /**
         * Retrieves the currently selected hours, minutes, and seconds in 24-hour format.
         * - If the `format24h` property is false, the method adjusts the hour value based on the AM/PM format.
         * - Defaults to 0 for hours, minutes, or seconds if their respective pickers are not available.
         *
         * @returns {Object} An object containing:
         *   - `hours` {number}: The selected hour in 24-hour format.
         *   - `minutes` {number}: The selected minute.
         *   - `seconds` {number}: The selected second.
         */
        getCurrentHMS() {
            let h = this.hoursPicker ? this.hoursPicker.getValue() : 0;
            let m = this.minutesPicker ? this.minutesPicker.getValue() : 0;
            let s = this.secondsPicker ? this.secondsPicker.getValue() : 0;

            if (!this.format24h) {
                if (this.currentAMPM === 'PM' && h < 12) h += 12;
                if (this.currentAMPM === 'AM' && h === 12) h = 0;
            }

            return { hours: h, minutes: m, seconds: s };
        },

        /**
         * Handles the event when the slider value changes during movement.
         * If the matrix is visible, it closes the matrix and emits an immediate event
         * based on the slider's current index.
         *
         * @param {number} idx - The index of the slider's current value.
         */
        onSliderChange(idx) {
            if (this.matrix.visible) {
                this.closeMatrix();
            }
            this._emitImmediateFromSlider(idx);
        },

        /**
         * Triggered when the slider movement is completed (after the user releases it).
         *
         * @param {number} idx - The index of the slider that was changed.
         */
        onSliderChangeFinish(idx) {
            const info = this._resolveSliderIndex(idx);
            const base = this.defaultDate ? date.extractDate(this.defaultDate, 'YYYY-MM-DD') : new Date();
            base.setHours(info.h24, info.m, info.s, 0);
            const formatted = date.formatDate(base, this.mask || 'HH:mm');
            this.$emit('update:modelValue', formatted);
        },

        /**
         * Emits intermediate time values while the slider is being moved.
         * Updates the current hours, minutes, and seconds based on the slider index.
         *
         * @param {number} idx - The index of the slider to resolve time values from.
         */
        _emitImmediateFromSlider(idx) {
            const info = this._resolveSliderIndex(idx);
            if (!info) return;

            this.currentHours = info.h24;
            this.currentMinutes = info.m;
            this.currentSeconds = info.s;
        },

        /**
         * Resolves the slider index to corresponding time values.
         *
         * @param {number} idx - The index of the slider to resolve.
         * @returns {Object|null} An object containing the resolved time values or null if the index is invalid.
         * @property {number} h24 - The hour in 24-hour format.
         * @property {number} hForPicker - The hour formatted for the picker (12-hour or 24-hour format).
         * @property {number} m - The minutes.
         * @property {number} s - The current seconds.
         * @property {string|null} nextPeriod - The period ('AM' or 'PM') if not in 24-hour format, otherwise null.
         */
        _resolveSliderIndex(idx) {
            const val = this.validTimes[idx];
            if (val == null) return null;

            const h24 = Math.floor(val / 60);
            const m = val % 60;
            const s = this.currentSeconds;

            const nextPeriod = this.format24h ? null : h24 >= 12 ? 'PM' : 'AM';
            const hForPicker = this.format24h ? h24 : h24 % 12 === 0 ? 12 : h24 % 12;

            return { h24, hForPicker, m, s, nextPeriod };
        },

        /**
         * Computes the appropriate step size for hour labels on a slider.
         *
         * This method determines the step size for displaying hour labels
         * on a slider based on the total number of hours and the maximum
         * number of markers allowed on the slider.
         *
         * @param {Array} hours - An array representing the hours to be displayed.
         * @returns {number} The computed step size for hour labels.
         */
        computeHourStep(hours) {
            const M = Math.max(1, this.sliderMaxMarkers ?? 7);
            const H = hours.length;

            if (H + 1 <= M) {
                return 1;
            }

            for (let k = 2; k <= H; k++) {
                const needed = Math.ceil(H / k) + 1;
                if (needed <= M && H % k === 0) {
                    return k;
                }
            }

            return Math.ceil(H / (M - 1));
        },

        /**
         * Sets the current time to "now" based on the system's current time.
         * Updates the hours, minutes, and seconds pickers accordingly.
         * Handles both 24-hour and 12-hour formats, adjusting the AM/PM value for 12-hour format.
         * Emits the updated time value after setting the pickers.
         */
        onClickNowButton() {
            const d = new Date();
            let h = d.getHours();
            const m = d.getMinutes();
            const s = d.getSeconds();

            if (this.format24h) {
                this.currentHours = h;
                this.currentAMPM = '';
            } else {
                this.currentAMPM = h >= 12 ? 'PM' : 'AM';
                h = h % 12;
                if (h === 0) h = 12;
                this.currentHours = h;
            }

            this.currentMinutes = m;
            this.currentSeconds = s;

            this.hoursPicker?.setValue(this.currentHours);
            this.minutesPicker?.setValue(this.currentMinutes);
            if (this.withSeconds && this.secondsPicker) {
                this.secondsPicker.setValue(this.currentSeconds);
            }

            this.emitValue();
        },

        /**
         * Determines the background color of a matrix button based on the current theme and state.
         *
         * @param {any} val - The value of the matrix button being evaluated.
         * @returns {string} - The background color for the matrix button.
         *                     Returns a specific color based on whether the dark theme is active
         *                     and if the button matches the current matrix value.
         */
        matrixBtnColor(val) {
            if (this.$q.dark.isActive || this.dark) {
                return val === this.matrix.current ? (this.color !== 'primary' ? this.color : 'primary') : 'grey-9';
            }
            return val === this.matrix.current ? 'primary' : 'grey';
        },

        /**
         * Determines the text color of a matrix button based on the current theme.
         * If the dark theme is active or explicitly set, the text color will be 'white'
         * for the currently selected matrix button and 'grey-5' for others.
         * Otherwise, the text color will be 'white' for the currently selected
         * matrix button and 'grey-8' for others.
         *
         * @param {any} val - The value of the matrix button to evaluate.
         * @returns {string} - The computed text color for the matrix button.
         */
        matrixBtnTextColor(val) {
            if (this.$q.dark.isActive || this.dark) {
                return val === this.matrix.current ? 'white' : 'grey-5';
            }
            return val === this.matrix.current ? 'white' : 'grey-8';
        },
    },
    watch: {
        /**
         * Watches for changes in the external model value and updates the pickers accordingly.
         * The handler function is triggered immediately upon component initialization.
         */
        modelValue: {
            handler() {
                this.setFromModel();
            },
            immediate: true,
        },
    },
};
</script>

<style lang="scss">
:root {
    --timepicker-item-h: 45px;
    --timepicker-visible-items: 5;
}
.time-picker {
    display: inline-flex;
    flex-direction: column;
    border-radius: $generic-border-radius;
    background: #fff;
    outline: 0;
    width: 290px;
    min-width: 290px;
    max-width: 100%;
    overflow: hidden;

    .q-btn {
        min-block-size: 45px;
        min-width: 45px;
        padding: 0 !important;
    }

    &__header {
        position: relative;
        min-height: 86px;
        color: #fff;
        background-color: var(--q-primary);
        padding: 16px;
        font-weight: 300;
        gap: 12px;

        > *,
        * {
            outline: none;
        }

        &-label {
            font-size: 28px;
            line-height: 1;
            letter-spacing: -0.00833em;
            gap: 4px;
        }

        &-ampm {
            font-size: 16px;
        }
    }
    &__ampm {
        opacity: 0.56;
        outline: 0;
        transition: opacity $generic-hover-transition;

        &--active,
        &:hover,
        &:focus {
            opacity: 1;
        }
    }

    &__now-button {
        color: var(--q-primary);
        top: 50%;
        transform: translateY(-50%);
        right: 16px;
        padding: 0 !important;
        background: white;
    }

    &__container-child {
        padding: 32px;
        gap: 16px;
        display: flex;
        flex-direction: column;
    }

    &__wheels-container {
        display: flex;
        width: 100%;
        height: 100%;
        justify-content: space-around;
        gap: 16px;
        position: relative;
    }

    &__wheels-content {
        display: flex;
        flex-direction: column;
        gap: 16px;

        .wheels {
            display: flex;
            align-items: center;
            position: relative;
            line-height: 1;
            letter-spacing: -0.00833em;

            .splitter {
                display: flex;
                align-items: center;
                height: var(--timepicker-item-h);
            }

            .wheel-container {
                display: flex;
                flex-direction: column;
                align-items: center;
                position: relative;
                gap: 0px;

                .arrow {
                    -webkit-touch-callout: none;
                    user-select: none;
                }
                .wheel {
                    width: var(--timepicker-item-h);
                    height: calc(var(--timepicker-item-h) * var(--timepicker-visible-items));
                    overflow: hidden;
                    position: relative;
                    user-select: none;
                    touch-action: none;
                    cursor: pointer;
                    &:active {
                        cursor: grabbing;
                    }

                    &--label {
                        position: absolute;
                        top: 2px;
                        width: 100%;
                        z-index: 1;
                        padding: 3px 0px;
                        font-size: 12px;
                        display: flex;
                        justify-content: center;
                        border-radius: 4px;
                    }

                    .items {
                        position: absolute;
                        left: 0;
                        right: 0;
                        top: 0;
                        font-size: 28px;
                        will-change: transform;
                        transition: transform $generic-hover-transition;

                        .item {
                            height: var(--timepicker-item-h);
                            line-height: var(--timepicker-item-h);
                            text-align: center;
                            // color: #333;
                        }
                    }

                    .highlight {
                        position: absolute;
                        top: 0;
                        left: 0;
                        right: 0;
                        height: 100%;
                        pointer-events: none;
                        background: linear-gradient(
                            180deg,
                            rgba(255, 255, 255, 1) 10%,
                            rgba(255, 255, 255, 0.6) 40%,
                            rgba(255, 255, 255, 0) 50%,
                            rgba(255, 255, 255, 0.6) 60%,
                            rgba(255, 255, 255, 1) 95%
                        );
                    }
                }
            }
        }

        .am-pm-container {
            display: flex;
            justify-content: center;
            row-gap: 8px;
            column-gap: 8px;

            flex-direction: column;
            position: absolute;
            right: -16px;
            top: -16;
        }
    }
    .time-matrix {
        position: absolute;
        inset: 0;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 999;
        background: rgba(0, 0, 0, 0.1);
        backdrop-filter: blur(1px);

        &--container {
            display: flex;
            flex-direction: column;
            border-radius: $generic-border-radius;
            background: white;
            padding: 24px 16px;
            gap: 24px;
            align-items: center;
        }
        &--label {
            font-size: 24px;
            line-height: 1;
        }
        &--grid {
            display: grid;
            gap: 6px;
            .q-btn {
                aspect-ratio: 1 / 1;
                padding: 0;
                line-height: 1.715em;
            }
        }
    }

    .q-slider {
        z-index: 2;
        &__text {
            font-size: 14px;
            &-container {
                display: flex;
                border-radius: 4px;
            }
        }
        &__marker-labels {
            max-width: 30px;
            text-align: center;
            line-height: 10px;
            &-container {
                font-size: 11px;
            }
        }
        &__track-container {
            padding: 0 0px 12px 0px;
        }
    }
    &--no-labels {
        .time-picker__wheels-container {
            .wheels {
                .wheel-container {
                    .wheel {
                        .highlight {
                            background: linear-gradient(
                                180deg,
                                rgba(255, 255, 255, 1) 5%,
                                rgba(255, 255, 255, 0.6) 40%,
                                rgba(255, 255, 255, 0) 50%,
                                rgba(255, 255, 255, 0.6) 60%,
                                rgba(255, 255, 255, 1) 95%
                            );
                        }
                    }
                }
            }
        }
    }
    &--slider-vertical:not(.time-picker--no-slider) {
        .time-picker__wheels-container {
            justify-content: space-between;
        }
        .q-slider {
            height: auto !important;

            &__track-container {
                padding: 0 5px 0 0px;
            }
        }

        .am-pm-container {
            flex-direction: row;
            position: relative;
            right: 0;
        }
    }

    &--dark {
        color: #fff;
        &.time-picker--no-labels {
            .time-picker__wheels-container {
                .wheels {
                    .wheel-container {
                        .wheel {
                            .highlight {
                                background: linear-gradient(
                                    180deg,
                                    rgba($dark, 1) 5%,
                                    rgba($dark, 0.6) 40%,
                                    rgba($dark, 0) 50%,
                                    rgba($dark, 0.6) 60%,
                                    rgba($dark, 1) 95%
                                );
                            }
                        }
                    }
                }
            }
        }
        &:not(.time-picker--no-labels) {
            .time-picker__wheels-content {
                .wheels {
                    .wheel-container {
                        .wheel {
                            .highlight {
                                background: linear-gradient(
                                    180deg,
                                    rgba($dark, 1) 10%,
                                    rgba($dark, 0.6) 40%,
                                    rgba($dark, 0) 50%,
                                    rgba($dark, 0.6) 60%,
                                    rgba($dark, 1) 95%
                                );
                            }
                        }
                    }
                }
            }
        }
        .time-picker {
            &__main {
                background: var(--q-dark);
            }
        }
        .time-matrix {
            &--container {
                background: $grey-10;
            }
        }
    }
}
</style>
