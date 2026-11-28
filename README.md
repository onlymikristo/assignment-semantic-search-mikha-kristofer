# Semantic Search & LLM Application — E-Commerce FAQ Assistant

Prototype aplikasi **Semantic Search** yang terintegrasi dengan **LLM (Google Gemini API)** menggunakan **FAISS** sebagai *vector database* untuk menjawab pertanyaan pelanggan e-commerce secara otomatis berdasarkan *knowledge base* FAQ.

---

## 1. Problem Statement & Knowledge Base

### Objective
Tim Customer Service e-commerce menerima ratusan pertanyaan repetitif setiap hari terkait pemesanan, pengiriman, pembayaran, hingga pengembalian barang. Proyek ini membangun prototipe awal asisten AI yang mampu:
1. Menemukan entri FAQ paling relevan secara semantik terhadap pertanyaan pelanggan—meskipun pelanggan menggunakan kata/frasa berbeda (parafrase/sinonim).
2. Menghasilkan jawaban yang natural, ramah, dan faktual menggunakan LLM berdasarkan konteks FAQ yang ditemukan.

### Sumber & Struktur Knowledge Base
- **File:** `data/ecommerce_faq_knowledge_base.csv` (disimpan utuh tanpa modifikasi).
- **Jumlah Entri:** 59 entri FAQ.
- **Kolom:** `faq_id`, `category`, `question`, `answer`.
- **Distribusi Kategori (8 Kategori):** Pemesanan (9), Pengiriman (9), Pembayaran (8), Pengembalian (8), Akun (7), Produk (7), Promo (6), dan Customer Service (5).

### Batasan & Asumsi
- Sistem **hanya** menjawab berdasarkan informasi yang tersedia di *knowledge base* FAQ (tidak menggunakan pengetahuan umum LLM).
- Jika pertanyaan berada di luar cakupan FAQ (*out-of-scope*), sistem akan menyatakan ketidaktahuan secara sopan dan menyarankan menghubungi Customer Service.
- Sistem dirancang untuk *single-turn Q&A* (belum menyimpan riwayat percakapan multi-turn) dan belum menerapkan *document chunking* karena tiap entri FAQ sudah berukuran ringkas.

---

## 2. Alur Sistem (Pipeline)

```text
[Ingest]  --> Memuat ecommerce_faq_knowledge_base.csv & menggabungkan (category + question + answer)
   |
[Embed]   --> Mengubah setiap unit FAQ menjadi vektor via Gemini Embeddings API (RETRIEVAL_DOCUMENT)
   |
[Store]   --> Normalisasi L2 & simpan seluruh vektor ke FAISS IndexFlatIP (Cosine Similarity) -> data/faq_faiss.index
   |
[Retrieve]--> Query pengguna di-embed (RETRIEVAL_QUERY), lalu dicari Top-K FAQ paling mirip di FAISS
   |
[Generate]--> Menyisipkan hasil retrieval ke Prompt Terstruktur (Persona, Task, Context, Format) -> Gemini LLM
```

---

## 3. Struktur Repository

```text
assignment-semantic-search-mikha-kristofer/
├── data/
│   ├── ecommerce_faq_knowledge_base.csv   # Knowledge base asli (tidak diubah)
│   └── faq_faiss.index                    # Vector database FAISS (dihasilkan saat notebook dijalankan)
├── notebook/
│   └── starter_notebook_semantic_search.ipynb  # Pipeline end-to-end & pengujian relevansi
├── documentation/
│   └── retrieval_test_results.md          # Dokumentasi ringkasan uji relevansi
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## 4. Pengujian Relevansi & Analisis

Sistem diuji menggunakan **6 query uji** yang mencakup 3 skenario:

| No | Tipe Query | Query Uji | Top-1 FAQ Terambil | Cosine Similarity | Evaluasi |
| ---- | ------------ | ----------- | -------------------- | ------------------- | ---------- |
| 1 | Direct FAQ | *"Bagaimana cara membatalkan pesanan yang sudah dibuat?"* | `[FAQ-3]` Bagaimana cara membatalkan pesanan yang sudah dibuat? | **0.7825** | Tepat di Rank 1; jawaban LLM akurat sesuai FAQ. |
| 2 | Direct FAQ | *"Berapa lama proses refund setelah pengembalian disetujui?"* | `[FAQ-25]` Berapa lama proses refund setelah pengembalian disetujui? | **0.8012** | Skor tertinggi; jawaban LLM ringkas & faktual. |
| 3 | Paraphrase / Sinonim | *"Barang yang saya terima penyok dan pecah, harus ngapain ya?"* | `[FAQ-16]` Apa yang harus dilakukan jika paket diterima dalam kondisi rusak? | **0.7837** | Berhasil menangkap makna *"penyok & pecah"* → *"kondisi rusak"*. |
| 4 | Paraphrase / Sinonim | *"Saya mau beli barang tapi bayarnya nyicil tiap bulan, bisa nggak?"* | `[FAQ-20]` Apakah saya bisa membayar dengan cicilan? | **0.7758** | Berhasil menangkap makna *"nyicil tiap bulan"* → *"cicilan"*. |
| 5 | Paraphrase / Sinonim | *"Kupon potongan harga saya gagal dipakai pas mau bayar, kenapa ya?"* | `[FAQ-38]` Kenapa kode voucher saya tidak bisa digunakan? | **0.7363** | Berhasil menangkap makna *"kupon potongan harga"* → *"kode voucher"*. |
| 6 | Out-of-Scope | *"Apakah platform ini menyediakan layanan tukar tambah HP bekas atau trade-in?"* | `[FAQ-30]` Apakah bisa menukar barang dengan ukuran/warna lain daripada refund? | **0.6654** | Skor terendah; LLM menolak dengan sopan tanpa mengarang kebijakan *trade-in*. |

### Analisis Relevansi

1. **Performa Retrieval (100% Akurat pada In-Scope Query):** Seluruh 5 query yang ada jawabannya di FAQ (termasuk 3 query berparafrase) berhasil mengambil entri yang tepat pada posisi Rank 1 dengan rentang skor **0.7363 – 0.8012**.
2. **Evaluasi Kasus Out-of-Scope & Kalibrasi Threshold:** Pada Test 6, query *trade-in HP bekas* menghasilkan skor **0.6654** terhadap `[FAQ-30]` karena kesamaan konsep *"menukar barang"*. Meski melewati `threshold = 0.55`, instruksi *grounding* ketat pada prompt mencegah halusinasi. Berdasarkan selisih skor relevan terendah (`0.7363`) dan *out-of-scope* (`0.6654`), *threshold* yang lebih optimal berada di kisaran **`0.70`**.

---

## 5. Keterbatasan Sistem

1. **Sensitivitas Similarity Threshold:** Nilai `0.55` masih meloloskan dokumen semi-relevan (*false positive*) seperti pada Test 6 (`0.6654`), sehingga perlu kalibrasi (misalnya ke `0.70`) seiring bertambahnya data FAQ.
2. **Single-Turn Context:** Belum mendukung percakapan lanjutan (*multi-turn memory*) seperti *"Kalau pakai BCA bagaimana?"* yang merujuk pada pertanyaan sebelumnya.
3. **Pure Dense Retrieval:** Untuk istilah sangat spesifik (misalnya kode promo/nomor resi), kombinasi *Hybrid Search* (BM25 + Semantic Search) dan *Reranker* dapat meningkatkan presisi lebih lanjut pada tahap pengembangan RAG penuh.

---

## 6. Cara Menjalankan Project

1. **Clone repository & masuk ke direktori project:**
   ```bash
   git clone https://github.com/<username>/assignment-semantic-search-mikha-kristofer.git
   cd assignment-semantic-search-mikha-kristofer
   ```
2. **Buat dan aktifkan virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```
3. **Instal dependensi:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Konfigurasi API Key:**
   Salin `.env.example` menjadi `.env`, lalu masukkan Gemini API Key Anda:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key
   ```
5. **Jalankan Notebook:**
   Buka `notebook/starter_notebook_semantic_search.ipynb` di VS Code atau Jupyter Notebook, lalu klik **Run All**.
