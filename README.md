### Well hello there!

This repository is meant to provide an example for *forking* a repository on GitHub.

Creating a *fork* is producing a personal copy of someone else's project. Forks act as a sort of bridge between the original repository and your personal copy. You can submit *Pull Requests* to help make other people's projects better by offering your changes up to the original project. Forking is at the core of social coding at GitHub.

After forking this repository, you can make some changes to the project, and submit [a Pull Request](https://github.com/octocat/Spoon-Knife/pulls) as practice.

For some more information on how to fork a repository, [check out our guide, "Forking Projects""](http://guides.github.com/overviews/forking/). Thanks! :sparkling_heart:
/*
  المصري لبيع الكتب - style.css
  أسماء الـ classes المستخدمة:
  .container                 حاوية المحتوى
  .hero                      واجهة الصفحة الرئيسية
  .slider > .slide           السلايدر (سحب باللمس)
  .filters > button.active   فلاتر المؤلفين
  .books > .book > .cover > img ، ثم h3 و .author و .price و .btn-whatsapp
  .whatsapp-float            زر الواتساب العائم
*/
@import url("https://fonts.googleapis.com/css2?family=Amiri:wght@700&family=Tajawal:wght@400;500;700&display=swap");

:root {
  --lapis: #12294a;
  --gold: #c9a24b;
  --paper: #fafaf7;
  --ink: #1c2331;
  --line: #d9dde5;
  --wa: #11804a;
}

*, *::before, *::after { box-sizing: border-box; }
html { direction: rtl; }
body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: "Tajawal", Tahoma, sans-serif;
  line-height: 1.7;
}
img { max-width: 100%; }
h1, h2, h3 { font-family: "Amiri", serif; line-height: 1.4; margin: 0 0 .5em; color: var(--lapis); }
h1 { font-size: clamp(2rem, 8vw, 3.4rem); }
h2 { font-size: clamp(1.6rem, 5vw, 2.2rem); }
:is(header, footer, .hero) :is(h1, h2, h3) { color: inherit; }
:focus-visible { outline: 3px solid var(--gold); outline-offset: 2px; }

.container { width: min(1100px, 100% - 32px); margin-inline: auto; }
section { padding-block: 32px; }

/* الهيدر والقائمة */
header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 12px 16px;
  background: var(--lapis);
  color: #fff;
  border-bottom: 3px solid var(--gold);
}
header .logo img, header img.logo { height: 56px; width: auto; }
nav { display: flex; gap: 4px; max-width: 100%; overflow-x: auto; }
nav a { padding: 8px 12px; color: inherit; text-decoration: none; white-space: nowrap; font-weight: 500; }
nav a:hover, nav a.active { color: var(--gold); }

/* الواجهة والسلايدر */
.hero { padding: 48px 16px; text-align: center; background: var(--lapis); color: #fff; }
.slider { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; }
.slide { flex: 0 0 100%; scroll-snap-align: start; }
.slide img { display: block; width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }

/* البحث والفلاتر */
input[type="search"] {
  width: 100%;
  max-width: 420px;
  padding: 12px 14px;
  font: inherit;
  color: var(--ink);
  background: #fff;
  border: 1.5px solid var(--line);
  border-radius: 8px;
}
.filters { display: flex; gap: 8px; overflow-x: auto; padding-block: 12px; }
.filters button {
  padding: 8px 18px;
  white-space: nowrap;
  cursor: pointer;
  font: inherit;
  color: var(--lapis);
  background: transparent;
  border: 1.5px solid var(--lapis);
  border-radius: 999px;
}
.filters button.active { color: #fff; background: var(--lapis); }

/* الكتب */
.books { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 28px 16px; }
.book { display: flex; flex-direction: column; gap: 6px; }
.book h3, .book p { margin: 0; }
.book h3 { font-size: 1.15rem; }
.cover {
  position: relative;
  aspect-ratio: 2 / 3;
  overflow: hidden;
  margin-bottom: 8px;
  border-radius: 2px 7px 7px 2px;
  box-shadow: -6px 10px 18px rgb(18 41 74 / .25);
}
.cover img { display: block; width: 100%; height: 100%; object-fit: cover; }
/* كعب الكتاب العربي على اليمين */
.cover::after {
  content: "";
  position: absolute;
  inset: 0 0 0 auto;
  width: 14px;
  pointer-events: none;
  background: linear-gradient(to left, rgb(0 0 0 / .35), rgb(255 255 255 / .3) 45%, transparent);
}
.author { font-size: .9rem; color: #5a6475; }
.price { font-weight: 700; }
.price:empty { display: none; }

/* الواتساب */
.btn-whatsapp {
  display: block;
  margin-top: auto;
  padding: 10px;
  text-align: center;
  text-decoration: none;
  font: inherit;
  font-weight: 700;
  color: #fff;
  background: var(--wa);
  border: 0;
  border-radius: 8px;
  cursor: pointer;
}
.whatsapp-float {
  position: fixed;
  left: 16px;
  bottom: calc(16px + env(safe-area-inset-bottom, 0px));
  z-index: 50;
  padding: 12px 18px;
  font-weight: 700;
  text-decoration: none;
  color: #fff;
  background: var(--wa);
  border-radius: 999px;
  box-shadow: 0 6px 16px rgb(0 0 0 / .25);
}

/* الفوتر */
footer {
  padding: 32px 16px 88px;
  text-align: center;
  color: #e8ecf3;
  background: var(--lapis);
  border-top: 3px solid var(--gold);
}
footer a { color: var(--gold); }
