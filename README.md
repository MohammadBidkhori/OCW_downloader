# OCW Downloader

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](downloadOCW.py)
[![Stars](https://img.shields.io/github/stars/MohammadBidkhori/OCW_downloader?style=flat-square)](https://github.com/MohammadBidkhori/OCW_downloader/stargazers)

A fast, concurrent Python CLI tool that batch-downloads lecture videos from **Ferdowsi University of Mashhad OpenCourseWare (`ocw.um.ac.ir`)** and organizes them neatly into episode folders with clean filenames.

## Features

- **Organized Output:** Automatically creates a course directory and per-section folders for every episode.
- **Concurrent Downloads:** Uses `ThreadPoolExecutor` (5 parallel workers) with live `tqdm` progress bars.
- **Filename Sanitization:** Strips invalid filesystem characters and cleans redundant labels so videos are ready for offline viewing.

## Installation

```bash
pip install requests beautifulsoup4 tqdm
```

## Usage

Run the script and paste a course URL (e.g., `https://ocw.um.ac.ir/course/یادگیری-عمیق/`):

```bash
python downloadOCW.py
```

---

<div dir="rtl">

## مستندات فارسی

اسکریپت پایتون برای دانلود گروهی و همزمان ویدئوهای دوره‌های **OpenCourseWare دانشگاه فردوسی مشهد (`ocw.um.ac.ir`)** برای استفاده آفلاین.

### قابلیت‌ها
- ساخت خودکار پوشه برای نام دوره و زیرپوشه جداگانه برای هر قسمت.
- دانلود همزمان تا **۵ فایل** با `ThreadPoolExecutor` و نمایش نوار پیشرفت `tqdm`.
- تمیزسازی خودکار نام فایل‌ها و حذف کاراکترهای غیرمجاز.

### نصب و اجرا

```bash
pip install requests beautifulsoup4 tqdm
python downloadOCW.py
```

سپس لینک دوره (مشابه `https://ocw.um.ac.ir/course/یادگیری-عمیق/`) را وارد کنید.

</div>
