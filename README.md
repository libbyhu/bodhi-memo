# 菩提晨課 Bodhi Memo

A single-page daily to-do list designed to be saved to a phone's home screen. Unfinished tasks carry over to the next day; completed tasks stay visible for the rest of the day they were completed and are hidden afterwards.

一個可加入手機主畫面的單頁每日待辦清單。未完成的事項自動延續到隔天；已完成的事項保留在當天畫面，隔天起不再顯示。

## Features

- Add, edit (tap the text), complete and delete tasks
- Automatic day rollover based on the device's local date, checked every minute and whenever the page becomes visible
- Carried-over tasks show how many days they have been open
- A daily line from the Heart Sutra (Xuanzang's translation, public domain), rotating through seven lines
- Optional personal background image, chosen from the device, resized to at most 1100 px tall and stored in `localStorage` (key `bodhi-memo-bg`); no image is bundled with the repository
- Light and dark themes following the system setting
- Mobile-first layout with safe-area support for home-screen use

## Visual design

The header illustration draws on imagery associated with Guanyin: a willow branch, a drop of pure water and a moon halo. Ripples under the drop grow with the number of tasks completed that day. The palette uses stone white, ink grey, bodhi-leaf green and a muted gold, with Noto Serif TC for headings and Noto Sans TC for task text.

## Data model

Each task is stored as one record:

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique id |
| `text` | string | Task content |
| `created` | `YYYY-MM-DD` | Local date the task was added |
| `ts` | number | Creation timestamp, used for ordering |
| `done` | boolean | Completion state |
| `doneDate` | `YYYY-MM-DD` \| null | Local date the task was completed |
| `doneTs` | number | Completion timestamp |

The page shows every task where `done` is false, plus tasks where `doneDate` equals today. No scheduled cleanup is required: the carry-over and hide-after-completion behaviour follows from this filter.

## Storage and privacy

Tasks are saved only in the browser's `localStorage` on the device in use (key `bodhi-memo-v1`). The page makes no requests other than loading fonts, and no task data is sent to any server, including the one hosting the page. Each person who opens the page has their own separate, private list.

On iOS, a page added to the home screen keeps its storage separate from Safari, so tasks added in one do not appear in the other. Clearing the browser's website data also removes the list.

## Running locally

No build step or dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Fonts load from Google Fonts; the page falls back to system fonts when offline.

## Tech

Plain HTML, CSS and JavaScript in one file. Inline SVG for the illustration.
