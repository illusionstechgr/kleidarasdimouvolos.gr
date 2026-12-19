KLEIDARADIKO DIMOU - WEBSITE
============================

Upload the WHOLE folder (index.html + images/) to your hosting.

1) KEY PHOTOS  ->  images/cars/
   Name: <brand><number>.jpg   (.png / .jpeg / .webp also work - NOT .jfif)
   Example: vw1.jpg, vw2.jpg, audi1.jpg, renault1.jpg, bmw1.jpg
   Number them 1, 2, 3... with no gaps - the site stops at the first missing number.
   The site finds them by itself; you don't need to edit any code.

2) BRAND LOGOS  ->  images/logos/
   Name: <brand>.png   Example: vw.png, audi.png, mercedes.png
   All 20 logos are already included. To replace one, overwrite its file.

Brand names to use in the file names:
   vw  audi  mercedes  bmw  toyota  opel  peugeot  citroen  renault  fiat
   ford  hyundai  kia  nissan  seat  skoda  suzuki  honda  mazda  mitsubishi

3) USING LINKS INSTEAD OF FILES
   Open index.html, find "PHOTOS" near the top of the script and add e.g.:
     vw:['https://link-to-photo-1.jpg','https://link-to-photo-2.jpg'],
   Logos from links go in "LOGOS" the same way:
     vw:'https://link-to-vw-logo.png',

4) ADD OR REMOVE A BRAND
   Edit the "BRANDS" list in index.html, e.g. ['volvo','Volvo'],

5) SEO - AFTER UPLOADING
   - Files robots.txt, sitemap.xml and og.jpg must stay in the main folder next to index.html.
   - Add the site to Google Search Console (search.google.com/search-console)
     and submit https://kleidarasdimouvolos.gr/sitemap.xml
   - Create / claim your Google Business Profile (google.com/business) with the
     same name, address and phones - this matters most for "κλειδαράς Βόλος" searches.
   - Language links for Google: ?lang=en, ?lang=it, ?lang=de, ?lang=sq
