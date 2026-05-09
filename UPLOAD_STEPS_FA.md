# کار دقیق برای ساخت لینک anonymous

این پوشه آماده شده است:

`00_ARTIFACT_RELEASE_2026-05-09/`

هدف این است که همین پوشه را به یک repo/صفحه عمومی upload کنیم، بعد با
`anonymous.4open.science` یک لینک anonymous بگیریم، و همان لینک را در هر سه مقاله
بگذاریم.

## امشب چه کار کن

1. یک repository جدید در GitHub بساز.
   - اسم پیشنهادی: `miws2026-artifacts`
   - بهتر است Public باشد، چون ابزار anonymous باید بتواند آن را بخواند.
   - README را خود GitHub نسازد؛ ما README آماده داریم.

2. محتوای این پوشه را داخل آن repo upload کن:
   - `00_ARTIFACT_RELEASE_2026-05-09/README.md`
   - `paper_A_eight_metrics/`
   - `paper_B_probe_distortion/`
   - `paper_C_gradient_phase_transition/`
   - `shared/`

3. بعد برو به:
   - `https://anonymous.4open.science/`

4. لینک GitHub repo را آنجا بده و لینک anonymous را بگیر.

5. همان لینک anonymous را برای من بفرست.

من بعدش سه کار انجام می‌دهم:

1. لینک را در `paperA_second/main.tex` می‌گذارم.
2. لینک را در `paperB_third/main.tex` می‌گذارم.
3. لینک را در `paperC_first/main.tex` می‌گذارم.

بعد PDFهای جدید را build می‌کنم.

## فردا چه کار می‌کنیم

فردا فایل‌های واقعی را اضافه می‌کنیم:

- کدها؛
- JSON/CSVهای کوچک؛
- logهای اصلی یا خلاصه‌شده؛
- manifest/checksum برای فایل‌های بزرگ مثل hidden-state arrays و `.npz`.

نکته مهم: اگر امشب لینک را داخل مقاله می‌گذاریم، مقصد لینک نباید خالی باشد.
همین READMEها کافی‌اند که صفحه خالی نباشد، ولی فردا باید محتوای واقعی کامل شود.
