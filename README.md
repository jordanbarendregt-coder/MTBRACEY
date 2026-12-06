[index (1).html](https://github.com/user-attachments/files/35943168/index.1.html)
<img width="512" height="512" alt="icon-512 (1)" src="https://github.com/user-attachments/assets/9172212f-79d5-4e5e-b8fd-875a79f6cb98" />
<img width="192" height="192" alt="icon-192 (1)" src="https://github.com/user-attachments/assets/b1592bc9-551f-4150-956b-4138789936ac" />
[manifest (1).json](https://github.com/user-attachments/files/35943172/manifest.1.json)[sw (1).js](https://github.com/user-attachments/files/35943177/sw.1.js)
const CACHE_NAME = 'mount-bracey-logs-v5';
const ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './icon-192.png',
  './icon-512.png'
];

self.addEventListener('install', (event) => {
  self.skipWaiting();
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS))
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(
        keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k))
      )
    ).then(() => self.clients.claim())
  );
});

self.addEventListener('fetch', (event) => {
  if (event.request.method !== 'GET') return;
  event.respondWith(
    caches.match(event.request).then((cached) => {
      return cached || fetch(event.request).then((response) => {
        const copy = response.clone();
        caches.open(CACHE_NAME).then((cache) => cache.put(event.request, copy));
        return response;
      }).catch(() => caches.match('./index.html'));
    })
  );
});
