SELF LOVE HOME — PIN-STYLE WEBSITE UPDATE

Changes:
- Replaced all embedded long-form video spaces with vertical 1080 × 1350 product compilation pins.
- Added product compilation images across homepage, category pages, and collection pages.
- Kept product-specific purchase buttons on collection pages; add your actual Amazon Special Links before launch.
- Added site-wide Share and Save controls. Share uses native device sharing where available, otherwise copies the URL. Save explains browser bookmark / Add to Home Screen steps.
- Added a PWA manifest and service worker for supported secure hosting, helping users install the site to their home screen.

Important:
1. The new images are illustrative category collages, not verified photos of specific products. Replace them with accurate product photos or original product pins before representing specific branded products.
2. Replace every placeholder href="#" in Amazon purchase buttons with the corresponding Amazon Special Link.
3. Host on HTTPS for service-worker and install support. Browser policies control whether Add to Home Screen / install prompts are available. The site cannot silently force a bookmark on every device.
4. Verify YouTube video information is no longer required for the pin-display layout.


PRODUCT IMAGE / 9:16 SHORT VIDEO SWAP
Every product card now has both an image element and a native HTML video element. In each product card, find:
  <img class="product-image" src="" ...>
  <source src="" type="video/mp4">
To show an image: put its image URL/path in the image src and leave the video source src empty.
To show a video: leave the image src empty and put a direct MP4/WebM URL in the video source src. Use vertical 9:16 video files. The script automatically displays the image when it loads; otherwise it displays a supplied video.
Use direct MP4/WebM file URLs for the native video tag, not a normal YouTube watch-page URL. Each product card includes its own Buy on Amazon button. Replace placeholder # destinations with your Amazon Special Links before publishing. Category and homepage listings now also include quick links to individual products.
