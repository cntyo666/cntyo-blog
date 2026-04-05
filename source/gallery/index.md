---
title: 航拍作品集
date: 2026-04-05 17:03:04
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap');

.gallery-wrapper {
    font-family: 'Noto Sans SC', -apple-system, BlinkMacSystemFont, sans-serif;
    background: #0a0a0f;
    min-height: 100vh;
    color: #fff;
    margin: -20px;
    padding: 0;
}

/* Hero Section */
.hero {
    position: relative;
    height: 70vh;
    min-height: 500px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    overflow: hidden;
    background: linear-gradient(180deg, #0a0a0f 0%, #1a1a2e 50%, #0a0a0f 100%);
}

.hero::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: 
        radial-gradient(ellipse at 20% 80%, rgba(0, 212, 255, 0.15) 0%, transparent 50%),
        radial-gradient(ellipse at 80% 20%, rgba(124, 58, 237, 0.15) 0%, transparent 50%),
        radial-gradient(ellipse at 50% 50%, rgba(244, 114, 182, 0.08) 0%, transparent 60%);
    pointer-events: none;
}

.hero-content {
    position: relative;
    z-index: 1;
    padding: 40px;
}

.author-name {
    font-size: 3.5rem;
    font-weight: 700;
    letter-spacing: 0.3em;
    margin-bottom: 16px;
    background: linear-gradient(135deg, #fff 0%, #a5b4fc 50%, #fff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

.author-title {
    font-size: 1rem;
    color: #6366f1;
    letter-spacing: 0.5em;
    text-transform: uppercase;
    margin-bottom: 40px;
    font-weight: 500;
}

.hero-stats {
    display: flex;
    gap: 60px;
    justify-content: center;
}

.stat-item {
    text-align: center;
}

.stat-number {
    font-size: 2.5rem;
    font-weight: 300;
    color: #00d4ff;
    display: block;
    line-height: 1;
}

.stat-label {
    font-size: 0.75rem;
    color: rgba(255,255,255,0.4);
    letter-spacing: 0.2em;
    margin-top: 8px;
    text-transform: uppercase;
}

/* Gallery Grid */
.gallery-section {
    padding: 60px 40px;
    max-width: 1600px;
    margin: 0 auto;
}

.section-header {
    text-align: center;
    margin-bottom: 50px;
}

.section-title {
    font-size: 1.25rem;
    font-weight: 500;
    letter-spacing: 0.3em;
    color: rgba(255,255,255,0.9);
    margin-bottom: 12px;
}

.section-line {
    width: 60px;
    height: 2px;
    background: linear-gradient(90deg, transparent, #6366f1, transparent);
    margin: 0 auto;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 20px;
}

.gallery-item {
    position: relative;
    border-radius: 8px;
    overflow: hidden;
    aspect-ratio: 16/10;
    cursor: pointer;
    background: #1a1a2e;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.gallery-item::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(180deg, transparent 50%, rgba(0,0,0,0.8) 100%);
    opacity: 0;
    transition: opacity 0.3s;
    z-index: 1;
}

.gallery-item:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.4), 0 0 0 1px rgba(99, 102, 241, 0.2);
}

.gallery-item:hover::before {
    opacity: 1;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.gallery-item:hover img {
    transform: scale(1.05);
}

.item-info {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 20px;
    z-index: 2;
    transform: translateY(20px);
    opacity: 0;
    transition: all 0.3s;
}

.gallery-item:hover .item-info {
    transform: translateY(0);
    opacity: 1;
}

.item-date {
    font-size: 0.7rem;
    color: #00d4ff;
    letter-spacing: 0.1em;
    margin-bottom: 4px;
}

.item-name {
    font-size: 0.85rem;
    color: rgba(255,255,255,0.9);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

/* Footer */
.gallery-footer {
    text-align: center;
    padding: 60px 40px;
    color: rgba(255,255,255,0.3);
    font-size: 0.8rem;
    letter-spacing: 0.2em;
}

/* Loading State */
.loading {
    text-align: center;
    padding: 60px;
    color: rgba(255,255,255,0.4);
}

/* Responsive */
@media (max-width: 768px) {
    .author-name {
        font-size: 2rem;
        letter-spacing: 0.2em;
    }
    .hero-stats {
        gap: 30px;
    }
    .gallery-grid {
        grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
        gap: 15px;
    }
    .gallery-section {
        padding: 40px 20px;
    }
}
</style>

<div class="gallery-wrapper">

<section class="hero">
    <div class="hero-content">
        <h1 class="author-name">罗若彤</h1>
        <p class="author-title">CNTYO 荣誉合作伙伴</p>
        <div class="hero-stats">
<div class="stat-item"><span class="stat-number" id="photo-count">30</span><div class="stat-label">精选作品</div></div><div class="stat-item"><span class="stat-number">2年</span><div class="stat-label">飞行经验</div></div>
        </div>
    </div>
</section>

<section class="gallery-section">
    <div class="section-header">
        <h2 class="section-title">精选作品</h2>
        <div class="section-line"></div>
    </div>
    <div class="gallery-grid" id="gallery">
        <div class="loading">加载中...</div>
    </div>
</section>

<footer class="gallery-footer">
    CAPTURED WITH POTENSIC EVE<br>
    2026 CNTYO
</footer>

</div>

<script>
// 精选航拍作品 - 30张代表作品
const mediaFiles = [
    {name: "PTSC_1452_20260328090502.JPG", type: "photo", date: "2026-03-28"},
    {name: "PTSC_1395_20260226170352.JPG", type: "photo", date: "2026-02-26"},
    {name: "PTSC_1355_20260216195012.JPG", type: "photo", date: "2026-02-16"},
    {name: "PTSC_1291_20260101103422.JPG", type: "photo", date: "2026-01-01"},
    {name: "PTSC_1287_20251228153914.JPG", type: "photo", date: "2025-12-28"},
    {name: "PTSC_1249_20251207142235.JPG", type: "photo", date: "2025-12-07"},
    {name: "PTSC_1229_20251205194908.JPG", type: "photo", date: "2025-12-05"},

    {name: "PTSC_1206_20251116164154.JPG", type: "photo", date: "2025-11-16"},
    {name: "PTSC_1193_20251107182414.JPG", type: "photo", date: "2025-11-07"},
    {name: "PTSC_1162_20251130171542.JPG", type: "photo", date: "2025-11-30"},
    {name: "PTSC_1098_001_20250813200538.JPG", type: "photo", date: "2025-08-13"},
    {name: "PTSC_1072_001_20250802192341.JPG", type: "photo", date: "2025-08-02"},
    {name: "PTSC_1060_20250729114101.JPG", type: "photo", date: "2025-07-29"},
    {name: "PTSC_1045_20250728182605.JPG", type: "photo", date: "2025-07-28"},
    {name: "PTSC_1036_20250724163733.JPG", type: "photo", date: "2025-07-24"},
    {name: "PTSC_1014_20250720151851.JPG", type: "photo", date: "2025-07-20"},
    {name: "PTSC_1006_20250717195804.JPG", type: "photo", date: "2025-07-17"},
    {name: "PTSC_0981_20250710075235.JPG", type: "photo", date: "2025-07-10"},
    {name: "PTSC_0969_20250710074821.JPG", type: "photo", date: "2025-07-10"},
    {name: "PTSC_0940_20250709195001.JPG", type: "photo", date: "2025-07-09"},
    {name: "PTSC_0927_20250705195342.JPG", type: "photo", date: "2025-07-05"},
    {name: "PTSC_0906_20250702193935.JPG", type: "photo", date: "2025-07-02"},
    {name: "PTSC_0642_20250630153907.JPG", type: "photo", date: "2025-06-30"},
    {name: "PTSC_0620_20250628194945.JPG", type: "photo", date: "2025-06-28"},
    {name: "PTSC_0444_20250611160049.JPG", type: "photo", date: "2025-06-11"},
    {name: "PTSC_0400_20250610202546.JPG", type: "photo", date: "2025-06-10"},
    {name: "PTSC_0376_20250602140118.JPG", type: "photo", date: "2025-06-02"},
    {name: "PTSC_0349_20250525171407.JPG", type: "photo", date: "2025-05-25"},
    {name: "PTSC_0306_20250524183214.JPG", type: "photo", date: "2025-05-24"},
    {name: "PTSC_0223_20250517181738.JPG", type: "photo", date: "2025-05-17"},
];

// 渲染画廊
const gallery = document.getElementById('gallery');
gallery.innerHTML = '';

mediaFiles.forEach(file => {
    const item = document.createElement('div');
    item.className = 'gallery-item';
    item.innerHTML = `
        <img src="/gallery/media/${file.name}" alt="${file.name}" loading="lazy">
        <div class="item-info">
            <div class="item-date">${file.date}</div>
            <div class="item-name">${file.name}</div>
        </div>
    `;
    gallery.appendChild(item);
});
</script>
