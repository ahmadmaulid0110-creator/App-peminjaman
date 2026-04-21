# App-peminjaman
Khusus pinjaman 

import streamlit as st
import sqlite3
import pandas as pd
from datetime import datetime

# 1. SETUP DATABASE
def init_db():
    conn = sqlite3.connect('data_peminjaman.db', check_same_thread=False)
    c = conn.cursor()
    # Tabel barang
    c.execute('''CREATE TABLE IF NOT EXISTS barang 
                 (id INTEGER PRIMARY KEY AUTOINCREMENT, nama TEXT, status TEXT)''')
    # Tabel riwayat peminjaman
    c.execute('''CREATE TABLE IF NOT EXISTS riwayat 
                 (id INTEGER PRIMARY KEY AUTOINCREMENT, nama_barang TEXT, peminjam TEXT, tgl_pinjam TEXT)''')
    
    # Isi data awal jika kosong
    c.execute("SELECT count(*) FROM barang")
    if c.fetchone()[0] == 0:
        c.execute("INSERT INTO barang (nama, status) VALUES ('Laptop Asus', 'Tersedia'), ('Proyektor Epson', 'Tersedia'), ('Kabel HDMI', 'Tersedia')")
    conn.commit()
    return conn

conn = init_db()
c = conn.cursor()

# 2. ANTARMUKA APLIKASI
st.set_page_config(page_title="Sistem Peminjaman", layout="wide")
st.title("💻 Aplikasi Peminjaman Barang")

menu = st.sidebar.radio("Menu", ["Stok Barang", "Pinjam Barang", "Kembalikan Barang", "Riwayat"])

# 3. LOGIKA APLIKASI
if menu == "Stok Barang":
    st.subheader("Daftar Barang Tersedia")
    df = pd.read_sql("SELECT * FROM barang", conn)
    st.table(df)

elif menu == "Pinjam Barang":
    st.subheader("Form Peminjaman")
    barang_tersedia = [row[0] for row in c.execute("SELECT nama FROM barang WHERE status='Tersedia'")]
    
    if barang_tersedia:
        peminjam = st.text_input("Nama Peminjam:")
        pilih_barang = st.selectbox("Pilih Barang:", barang_tersedia)
        
        if st.button("Proses Pinjam"):
            if peminjam:
                # Update status
                c.execute("UPDATE barang SET status='Dipinjam' WHERE nama=?", (pilih_barang,))
                # Catat riwayat
                tgl = datetime.now().strftime("%Y-%m-%d %H:%M")
                c.execute("INSERT INTO riwayat (nama_barang, peminjam, tgl_pinjam) VALUES (?, ?, ?)", (pilih_barang, peminjam, tgl))
                conn.commit()
                st.success(f"Berhasil meminjam {pilih_barang}!")
            else:
                st.error("Nama peminjam wajib diisi!")
    else:
        st.warning("Tidak ada barang yang tersedia.")

elif menu == "Kembalikan Barang":
    st.subheader("Form Pengembalian")
    barang_dipinjam = [row[0] for row in c.execute("SELECT nama FROM barang WHERE status='Dipinjam'")]
    
    if barang_dipinjam:
        pilih_barang = st.selectbox("Pilih Barang yang dikembalikan:", barang_dipinjam)
        if st.button("Konfirmasi Pengembalian"):
            c.execute("UPDATE barang SET status='Tersedia' WHERE nama=?", (pilih_barang,))
            conn.commit()
            st.success(f"{pilih_barang} berhasil dikembalikan ke gudang.")
    else:
        st.info("Tidak ada barang yang sedang dipinjam.")

elif menu == "Riwayat":
    st.subheader("Log Peminjaman")
    df_riwayat = pd.read_sql("SELECT * FROM riwayat", conn)
    st.dataframe(df_riwayat)
