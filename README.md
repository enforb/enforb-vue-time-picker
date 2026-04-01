# Vue Wheel Time Picker

A custom wheel-based time picker component for Vue.js, built with the Quasar framework. This component provides an intuitive, touch-friendly interface for selecting time, with support for 12/24-hour formats, optional seconds, slider integration, and matrix selection.

## Features

- **Wheel-based selection**: Smooth scrolling wheels for hours, minutes, and seconds.
- **12/24-hour format**: Toggle between AM/PM and 24-hour formats.
- **Optional seconds**: Enable/disable seconds display.
- **Slider integration**: Optional slider for quick time selection.
- **Matrix selection**: Grid overlay for fast value picking.
- **Customizable**: Extensive props for colors, labels, and behavior.
- **Accessible**: Keyboard and touch support.
- **Quasar integration**: Uses Quasar's date utilities and styling.

## Installation

1. Ensure you have Quasar installed in your Vue project:
   ```bash
   npm install quasar
   ```

2. Copy the `TimePicker.vue` component into your project's `src/components/` directory.

3. Import and use it in your Vue components:
   ```javascript
   import TimePicker from '@/components/TimePicker.vue';
   ```

## Usage

### Basic Example

```vue
<template>
  <div>
    <TimePicker v-model="selectedTime" />
    <p>Selected time: {{ selectedTime }}</p>
  </div>
</template>

<script>
import TimePicker from '@/components/TimePicker.vue';

export default {
  components: { TimePicker },
  data() {
    return {
      selectedTime: '14:30'
    };
  }
};
</script>
```

### With Seconds and 12-Hour Format

```vue
<TimePicker 
  v-model="selectedTime" 
  :with-seconds="true" 
  :format24h="false" 
  color="primary" 
/>
```

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `modelValue` | String | Required | The selected time in 'HH:mm' or 'HH:mm:ss' format. |
| `mask` | String | 'HH:mm' | Time format mask (e.g., 'HH:mm', 'hh:mm A'). |
| `defaultDate` | String | '' | Default date for formatting (YYYY/MM/DD). |
| `timeFrom` | String | null | Earliest selectable time ('HH:mm'). |
| `timeTo` | String | null | Latest selectable time ('HH:mm'). |
| `optionsFn` | Function | null | Custom function to filter allowed times. |
| `noLabels` | Boolean | false | Hide labels above wheels. |
| `disabled` | Boolean | false | Disable the component. |
| `nowBtn` | Boolean | false | Show "Now" button. |
| `color` | String | 'primary' | Theme color. |
| `textColor` | String | null | Text color. |
| `dark` | Boolean | false | Dark mode. |
| `locale` | String | Quasar locale | Localization for labels. |
| `localeLabels` | Object | {} | Custom labels for hours/minutes/seconds. |
| `format24h` | Boolean | false | Use 24-hour format. |
| `hourFrom` | Number | 0 | Minimum hour. |
| `hourTo` | Number | 23 | Maximum hour. |
| `hourOptions` | Array | null | Allowed hours. |
| `hourStepMatrix` | Number | 1 | Step for matrix hours. |
| `minuteFrom` | Number | 0 | Minimum minute. |
| `minuteTo` | Number | 59 | Maximum minute. |
| `minuteOptions` | Array | null | Allowed minutes. |
| `minuteStep` | Number | 1 | Minute step. |
| `minuteStepMatrix` | Number | 5 | Step for matrix minutes. |
| `withSeconds` | Boolean | false | Include seconds. |
| `secondStep` | Number | 1 | Second step. |
| `secondOptions` | Array | null | Allowed seconds. |
| `secondStepMatrix` | Number | 5 | Step for matrix seconds. |
| `noSlider` | Boolean | false | Hide slider. |
| `sliderColor` | String | 'primary' | Slider color. |
| `sliderVertical` | Boolean | false | Vertical slider. |
| `sliderMaxMarkers` | Number | 7 | Max slider markers. |
| `sliderStep` | Number | 15 | Slider step in minutes. |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `update:modelValue` | String | Emitted when time changes. |

## Styling

The component uses SCSS variables and Quasar's color system. Customize via CSS variables:

```scss
:root {
  --timepicker-item-h: 45px;
  --timepicker-visible-items: 5;
}
```

## Dependencies

- Vue.js 2+
- Quasar Framework

## License

MIT License - see LICENSE file for details.

## Author

Michal Serbak  
GitHub: https://github.com/enforbAlzi

## Contributing

Feel free to submit issues or pull requests on GitHub.

## Project status

If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
