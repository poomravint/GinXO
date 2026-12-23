# GinXO Web Edition

A responsive, **100% offline-first** web edition of the **GinXO** party board game, built as a standalone single-file application (`index.html`) for PC, tablet, and mobile devices—no backend, internet connection, or real-time syncing required.

**Live Demo:** https://poomravint.github.io/GinXO/

## Features

- **Offline Per-Device Play:** Each player can open the app independently on their own phone, tablet, or PC to manage their personal board, marks, and score without relying on a server.
- **Dual Game Modes:**
  - **โหมดผู้เล่น (Player Mode):** Personal board generator/shuffler, manual edit & lock toggle, tap-to-mark/unmark tiles, score counter, and privacy blur toggle.
  - **โหมดคนคุม / กองกลาง (Host / Deck Mode):** Shared deck drawer with flip animation, non-repeating draws per round, drawn history strip, and optional turn timer with Web Audio API alerts.
- **Categorized Thai Topic Deck (`CARDS`):** Includes **124 curated Thai topics** organized across **6 toggleable categories**:
  - `อาหาร & เครื่องดื่ม` (26 topics)
  - `ของใช้ & ชีวิตประจำวัน` (33 topics)
  - `สัตว์ ธรรมชาติ & สถานที่` (25 topics)
  - `บันเทิง กีฬา & ไลฟ์สไตล์` (19 topics)
  - `วัยเรียน & การทำงาน` (9 topics)
  - `ปาร์ตี้ ความสัมพันธ์ & กวนๆ` (12 topics)
- **Easy to Customize:** All topics live inside a single `CARDS` object at the top of `<script>`, making it simple to add, edit, or toggle categories.
- **Responsive & Touch-Friendly:** Designed for portrait mobile, tablet, and desktop screens with large touch targets, `touch-action: manipulation`, and safe-area inset support.
- **Local Persistence:** Automatically saves boards, marks, scores, drawn history, and selected categories in `localStorage`.

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/poomravint/GinXO.git](https://github.com/poomravint/GinXO.git)
   cd GinXO
