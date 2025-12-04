from IPython.display import HTML, display
import folium
import webbrowser
import base64

# =============================
# 1. Membuat Peta Folium
# =============================
m = folium.Map(location=[-6.9, 110.4], zoom_start=10)

folium.Marker(
    [-6.99, 110.42], popup="Banjir - Sumatera", tooltip="Banjir"
).add_to(m)

folium.Marker(
    [-7.54, 110.44], popup="Gunung Merapi", tooltip="Gunung Meletus"
).add_to(m)

map_html = m._repr_html_()

# =============================
# 2. HTML Website
# =============================
html_code = f"""
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Website Edukasi Bencana</title>
<style>
body {{
    font-family: Arial, sans-serif;
}}
.header {{
    background: #0077b6;
    padding: 20px;
    color: white;
    text-align: center;
    font-size: 28px;
    font-weight: bold;
}}
.nav {{
    background: #023e8a;
    padding: 10px;
    display: flex;
    gap: 20px;
}}
.nav a {{
    color: white;
    text-decoration: none;
    font-size: 18px;
}}
.section {{
    padding: 20px;
}}
.card {{
    background: #e3f2fd;
    padding: 15px;
    border-radius: 10px;
    margin-bottom: 10px;
}}
.footer {{
    background: #03045e;
    color: white;
    text-align: center;
    padding: 10px;
}}
</style>
</head>

<body>

<div class="header"> EDUKASI BENCANA ALAM </div>

<div class="nav">
    <a href="#beranda">Beranda</a>
    <a href="#jenis">Jenis Bencana</a>
    <a href="#mitigasi">Mitigasi</a>
    <a href="#peta">Peta</a>
</div>

<div class="section" id="beranda">
    <h2>Beranda</h2>
    <div class="card">
        Indonesia adalah negara dengan tingkat risiko bencana tinggi. 
        Website ini memberikan edukasi tentang jenis bencana, mitigasi, dan peta rawan bencana.
    </div>
</div>

<div class="section" id="jenis">
    <h2>Jenis Bencana</h2>
    <div class="card">🌋 <b>Gunung Meletus</b> — Letusan magma,gunung meletus disebabkan karena magma yang ada di dalam perut bumi keluar.</div>
    <div class="card">🌊 <b>Tsunami</b> — Gelombang besar akibat gempa laut.tsunami ini sangat berbahaya,tanda tanda akan adanya tsunami itu seperti surutnya air laut</div>
    <div class="card">💧 <b>Banjir Bandang</b> — Banjir bandang adalah bencana alam yang terjadi karena disebabkan oleh alami dan ulah manusia, Tapi banjir bandang seringkali disebabkan oleh ulah manusia seperti buang sampah sembarang, penebangan pohon yang besar, .</div>
    <div class="card">🌪️ <b>Angin Puting Beliung</b> — Angin kencang berputar.</div>
</div>

<div class="section" id="mitigasi">
    <h2>Mitigasi</h2>
    <div class="card">
        <b>Sebelum:</b> Siapkan tas siaga, ketahui jalur evakuasi.
    </div>
    <div class="card">
        <b>Saat:</b> Tetap tenang, lindungi kepala, ikuti instruksi petugas.
    </div>
    <div class="card">
        <b>Setelah:</b> Periksa keluarga, hindari area berbahaya.
    </div>
</div>

<div class="section" id="peta">
    <h2>Peta Rawan Bencana</h2>
    {map_html}
</div>

<div class="footer">© 2025 Edukasi Bencana Indonesia</div>

</body>
</html>
"""

# =============================
# 3. Simpan file HTML
# =============================
file_path = "edukasi_bencana.html"
with open(file_path, "w", encoding="utf-8") as f:
    f.write(html_code)

# =============================
# 4. Tampilkan Website di Notebook
# =============================
display(HTML(html_code))

# =============================
# 5. Buat tombol download HTML
# =============================
b64 = base64.b64encode(html_code.encode()).decode()
download_button = f'''
<a download="edukasi_bencana.html" 
   href="data:text/html;base64,{b64}"
   style="font-size:18px; padding:10px 15px; background:#0077b6; color:white; border-radius:8px; text-decoration:none;">
   ⬇ Download Website (HTML)
</a>
'''

display(HTML(download_button))

# =============================
# 6. Buka otomatis di Chrome
# =============================
webbrowser.open(file_path)
print("Website dibuka di Chrome!")
