# Flutter

CDN 托管 Web 时，Service Worker 加载种子数据会形成缓存；种子数据高频更新，Service Worker 本身却不变，缓存不会随之失效。

## 现象

CDN 托管 Web 时，Service Worker 加载种子数据会形成缓存。

## 原因

种子数据在高频更新，Service Worker 不会变化——种子数据的更新不体现在 Service Worker 文件上，缓存因此不刷新。
