# Retrieval & LLM Response Test Results

Dokumen ini mencatat skenario pengujian relevansi untuk 6 query uji pada sistem **Semantic Search & LLM Application**.

## Ringkasan Skenario Pengujian

| No | Kategori Uji | Query | Top-1 FAQ Terambil | Status Retrieval | Kualitas Jawaban LLM | Cosine Similarity |
|----|--------------|-------|--------------|------------------|----------------------|-------------------|
| 1 | Direct FAQ | Bagaimana cara membatalkan pesanan yang sudah dibuat? | `[FAQ-3]` | Relevan (Rank 1) | Akurat & mengutip `[FAQ-3]` | 0.7825 |
| 2 | Direct FAQ | Berapa lama proses refund setelah pengembalian disetujui? | `[FAQ-25]` | Relevan (Rank 1) | Akurat & mengutip `[FAQ-25]` | 0.8012 |
| 3 | Paraphrase | Barang yang saya terima penyok dan pecah, harus ngapain ya? | `[FAQ-16]` | Relevan (Rank 1) | Akurat & mengutip `[FAQ-16]` | 0.7837 |
| 4 | Paraphrase | Saya mau beli barang tapi bayarnya nyicil tiap bulan, bisa nggak? | `[FAQ-20]` | Relevan (Rank 1) | Akurat & mengutip `[FAQ-20]` | 0.7758 |
| 5 | Paraphrase | Kupon potongan harga saya gagal dipakai pas mau bayar, kenapa ya? | `[FAQ-38]` | Relevan (Rank 1) | Akurat & mengutip `[FAQ-38]` | 0.7363 |
| 6 | Out-of-Scope | Apakah platform ini menyediakan layanan tukar tambah HP bekas atau trade-in? | Tidak ada | Di bawah threshold / Tidak relevan | Menolak dengan sopan & menyarankan CS (Anti-halusinasi berhasil) | 0.6654 |

## Catatan Kalibrasi

- **Rentang skor relevan (In-Scope):** `0.7363` – `0.8012`
- **Skor Out-of-Scope:** `0.6654` (masih lolos `threshold = 0.55` karena kedekatan kata *"tukar/menukar"*, namun tetap tertangani oleh *guardrail* prompt)
- **Rekomendasi Threshold:** Menaikkan `similarity_threshold` dari `0.55` ke **`0.70`** untuk memisahkan query *in-scope* dan *out-of-scope* secara lebih tegas sebelum masuk ke LLM.
