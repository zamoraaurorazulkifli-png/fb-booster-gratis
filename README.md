# fb-booster-gratis
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#1877f2">
<title>FB Booster Gratis</title>
<style>
:root{font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;color:#172033;background:#f3f6fb}
*{box-sizing:border-box}body{margin:0}.top{background:#1877f2;color:white;padding:24px 18px 28px;border-radius:0 0 22px 22px}
h1{font-size:25px;margin:0 0 6px}.sub{opacity:.92;font-size:14px}
main{max-width:720px;margin:auto;padding:16px}.card{background:white;border-radius:16px;padding:16px;margin:12px 0;box-shadow:0 3px 14px #14213d0d}
h2{font-size:18px;margin:0 0 10px}.muted{color:#64748b;font-size:13px;line-height:1.5}
label{display:block;font-weight:600;font-size:14px;margin:12px 0 6px}
input,select,textarea{width:100%;border:1px solid #d7deea;border-radius:10px;padding:12px;font:inherit;background:white}
textarea{min-height:90px;resize:vertical}
button{border:0;border-radius:10px;background:#1877f2;color:white;font-weight:700;padding:12px 15px;font:inherit;cursor:pointer}
button.secondary{background:#eaf2ff;color:#1459b8}button:active{transform:scale(.99)}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}.result{white-space:pre-wrap;background:#f5f8ff;border-radius:10px;padding:12px;margin-top:12px;min-height:42px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.stat{background:#f5f8ff;border-radius:12px;padding:12px;text-align:center}.stat b{display:block;font-size:22px;color:#1459b8}
.check{display:flex;align-items:center;gap:9px;margin:10px 0}.check input{width:auto}
footer{text-align:center;color:#64748b;font-size:12px;padding:18px}
</style>
</head>
<body>
<header class="top">
  <h1>FB Booster Gratis 🚀</h1>
  <div class="sub">Bantu postinganmu menjangkau lebih banyak orang secara organik.</div>
</header>
<main>
  <section class="card">
    <h2>✨ Buat caption</h2>
    <label for="tema">Topik postingan</label>
    <input id="tema" placeholder="Contoh: jualan kue, kegiatan hari ini">
    <label for="gaya">Gaya caption</label>
    <select id="gaya"><option value="santai">Santai dan akrab</option><option value="promosi">Promosi produk</option><option value="tanya">Mengajak diskusi</option></select>
    <div class="actions"><button onclick="buatCaption()">Buat caption</button></div>
    <div id="caption" class="result" aria-live="polite">Caption buatanmu akan muncul di sini.</div>
    <div class="actions"><button class="secondary" onclick="salin('caption')">Salin caption</button></div>
  </section>

  <section class="card">
    <h2>#️⃣ Ide hashtag</h2>
    <label for="tagtopik">Topik atau kata kunci</label>
    <input id="tagtopik" placeholder="Contoh: kuliner Kendari">
    <div class="actions"><button onclick="buatTag()">Buat hashtag</button></div>
    <div id="hashtags" class="result" aria-live="polite">Hashtag akan muncul di sini.</div>
    <div class="actions"><button class="secondary" onclick="salin('hashtags')">Salin hashtag</button></div>
  </section>

  <section class="card">
    <h2>📊 Catat hasil postingan</h2>
    <p class="muted">Isi angka dari insight Facebook-mu. Data disimpan di perangkat ini saja.</p>
    <div class="stats">
      <div class="stat"><b id="vView">0</b><span class="muted">View</span></div>
      <div class="stat"><b id="vLike">0</b><span class="muted">Like</span></div>
      <div class="stat"><b id="vKomen">0</b><span class="muted">Komentar</span></div>
    </div>
    <label for="view">Jumlah view</label><input id="view" type="number" min="0" placeholder="0">
    <label for="like">Jumlah like</label><input id="like" type="number" min="0" placeholder="0">
    <label for="komen">Jumlah komentar</label><input id="komen" type="number" min="0" placeholder="0">
    <div class="actions"><button onclick="simpanStat()">Simpan catatan</button><button class="secondary" onclick="resetStat()">Reset</button></div>
  </section>

  <section class="card">
    <h2>✅ Checklist sebelum posting</h2>
    <label class="check"><input type="checkbox"> Foto atau video jelas dan menarik</label>
    <label class="check"><input type="checkbox"> Caption singkat dan mudah dipahami</label>
    <label class="check"><input type="checkbox"> Ada pertanyaan yang mengundang komentar asli</label>
    <label class="check"><input type="checkbox"> Sudah memilih waktu audiens aktif</label>
    <label class="check"><input type="checkbox"> Konten sesuai aturan Facebook</label>
  </section>

  <section class="card">
    <h2>💡 Tips jangkauan</h2>
    <ul class="muted">
      <li>Unggah video orisinal dengan pembuka yang menarik.</li>
      <li>Balas komentar dengan ramah dan relevan.</li>
      <li>Posting konsisten, lalu pelajari insight.</li>
      <li>Hindari membeli like, view, atau komentar palsu.</li>
