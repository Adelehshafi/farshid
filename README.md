# Farshid: a local business guide for Tehran

Find cafés, dentists, mechanics, and more, compare them on a map, read reviews, and book a visit. It opens in English, with a button for Persian (right to left).

**Live demo:** https://adelehshafi.github.io/farshid/ (in Persian: https://adelehshafi.github.io/farshid/?lang=fa)

![Home page in English](docs/home-en.jpg)
![Collections and popular places](docs/listings.jpg)

## The business problem

People choose a local business from scattered posts and old reviews. Owners have no simple way to show their hours, answer questions, or take a booking.

## What you can try

- Search by category and neighborhood, with an interactive city map
- Business pages with reviews, photos, questions, and opening hours
- Bookings, saved places, and a demo login (the code is shown on screen)
- A business owner area with statistics, and an admin area for reviews and categories
- English and Persian, light and dark

## Engineering notes

- The city map is drawn from vector data in the page, so it needs no map service or API key.
- Text typed by visitors is escaped before it is shown.
- Saved places and bookings stay in this browser (`localStorage`), and the page still works when storage is blocked.
- Dates, digits, and clock format follow the language: 12-hour in English, 24-hour in Persian.

## Built with

HTML, CSS, and JavaScript, with no framework and no build step. Map data © OpenStreetMap contributors.

## Run it

Open `index.html` in a browser, or serve the folder with any static server.

<img src="docs/mobile.jpg" alt="Mobile view" width="280">

## Note

This is an interactive front-end prototype. Names, prices, and contact details are sample data, and nothing is sent to a server.

## License

The code is available under the [MIT License](LICENSE). Map data © OpenStreetMap contributors keeps its own license (ODbL).

---

<div dir="rtl">

## فرشید؛ راهنمای کسب‌وکارهای تهران

سایتی برای پیدا کردن کافه، دندان‌پزشک، تعمیرگاه و کسب‌وکارهای دیگر شهر: جستجو و نقشه‌ی تعاملی، نظر و عکس کاربران، رزرو، پنل صاحب کسب‌وکار و پنل مدیریت؛ فارسی و انگلیسی، با حالت روشن و تاریک.

نمونه‌ی تعاملی رابط کاربری است؛ نام‌ها، قیمت‌ها و اطلاعات تماس فرضی هستند و چیزی به سرور فرستاده نمی‌شود.

</div>
