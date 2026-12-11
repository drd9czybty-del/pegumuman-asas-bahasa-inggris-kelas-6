
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pengumuman ASAS Bahasa Inggris 2026</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<style>
* {
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    margin: 0;
    background: #eef2f7;
    color: #25344a;
}

.container {
    max-width: 480px;
    margin: 45px auto;
    padding: 20px;
}

.login, .result {
    background: white;
    border-radius: 18px;
    padding: 28px;
    box-shadow: 0 8px 30px rgba(0,0,0,.07);
}

.header {
    background: #17365d;
    color: white;
    text-align: center;
    padding: 25px 15px;
    border-radius: 13px;
    margin-bottom: 25px;
}

.header h2 {
    margin: 0 0 8px;
    font-size: 21px;
}

.header p {
    margin: 4px;
    font-size: 12px;
    letter-spacing: 1px;
}

label {
    display: block;
    margin: 16px 0 7px;
    font-size: 13px;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 13px;
    border: 1px solid #d7deea;
    border-radius: 9px;
    font-size: 14px;
    outline: none;
    background: white;
}

input:focus, select:focus {
    border-color: #17365d;
}

button {
    width: 100%;
    padding: 14px;
    border: none;
    border-radius: 9px;
    background: #17365d;
    color: white;
    font-weight: bold;
    font-size: 14px;
    cursor: pointer;
    margin-top: 20px;
}

button:hover {
    opacity: .9;
}

.error {
    color: #dc3545;
    font-size: 13px;
    margin-top: 12px;
    text-align: center;
}

.hidden {
    display: none;
}

/* RESULT CARD */

.result {
    padding: 0;
    overflow: hidden;
}

.result-header {
    background: #17365d;
    color: white;
    text-align: center;
    padding: 28px 15px;
}

.result-header h2 {
    margin: 0 0 8px;
    font-size: 21px;
}

.result-header p {
    font-size: 11px;
    letter-spacing: 1px;
    margin: 5px;
}

.result-body {
    padding: 25px;
}

.student {
    text-align: center;
    margin-bottom: 22px;
}

.student h2 {
    font-size: 23px;
    margin: 12px 0 7px;
    text-transform: uppercase;
}

.student p {
    font-size: 13px;
    color: #68768a;
    margin: 5px;
}

.grade {
    display: inline-block;
    background: #e7effa;
    color: #17365d;
    padding: 7px 16px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: bold;
}

.score {
    text-align: center;
    padding: 20px 0;
}

.score h1 {
    font-size: 76px;
    margin: 0;
    color: #17365d;
    line-height: 1.1;
}

.score p {
    color: #8994a4;
    font-size: 11px;
    letter-spacing: 2px;
    margin: 8px;
}

.status {
    display: inline-block;
    background: #e3f5e9;
    color: #18834b;
    font-weight: bold;
    padding: 9px 23px;
    border-radius: 30px;
    font-size: 13px;
}

.stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin: 22px 0;
}

.stat {
    text-align: center;
    padding: 18px 10px;
    border-radius: 12px;
    background: #f3f6fa;
}

.stat h2 {
    margin: 0;
    font-size: 30px;
}

.stat p {
    margin: 7px 0 0;
    font-size: 10px;
    color: #788598;
    letter-spacing: .5px;
}

.correct {
    color: #16844c;
}

.wrong {
    color: #dc4c4c;
}

.evaluation {
    background: #f5f7fa;
    border-radius: 12px;
    padding: 17px;
    font-size: 13px;
}

.evaluation h4 {
    margin: 0 0 15px;
}

.eval-row {
    display: flex;
    justify-content: space-between;
    margin: 12px 0;
    gap: 10px;
}

.eval-row span {
    color: #738096;
}

.footer {
    text-align: center;
    border-top: 1px solid #e8edf3;
    margin-top: 22px;
    padding-top: 18px;
    color: #8994a4;
    font-size: 10px;
    line-height: 1.7;
}

.download {
    background: #198754;
}

.back {
    background: #788598;
    margin-top: 10px;
}

@media(max-width: 500px) {
    .container {
        margin: 15px auto;
        padding: 12px;
    }
}
</style>
</head>

<body>

<div class="container">

<!-- LOGIN PAGE -->

<div class="login" id="loginPage">

    <div class="header">
        <h2>SDN PALUMBONSARI I</h2>
        <p>PENGUMUMAN HASIL ASAS 2026</p>
        <p>BAHASA INGGRIS • KELAS VI</p>
    </div>

    <h3 style="text-align:center">Login Siswa</h3>
    <p style="text-align:center;color:#8994a4;font-size:13px">
        Silakan masukkan identitas untuk melihat hasil ujian.
    </p>

    <label>Kelas</label>
    <select id="kelas">
        <option value="">Pilih Kelas</option>
        <option>6A</option>
        <option>6B</option>
        <option>6C</option>
    </select>

    <label>Nama Lengkap (Gunakan Huruf Kapital)</label>
    <input type="text" id="nama"
        placeholder="CONTOH: SANDI PRAYOGI"
        oninput="this.value=this.value.toUpperCase()">

    <label>Grade Akademik</label>
    <select id="grade">
        <option value="">Pilih Grade</option>
        <option>A</option>
        <option>B</option>
        <option>C</option>
        <option>D</option>
    </select>

    <button onclick="login()">LIHAT HASIL UJIAN</button>

    <div class="error" id="error"></div>

    <p style="text-align:center;color:#a0a9b7;font-size:10px;margin-top:25px">
        © 2026 SDN Palumbonsari I
    </p>

</div>


<!-- RESULT PAGE -->

<div id="resultPage" class="hidden">

    <div class="result" id="resultCard">

        <div class="result-header">
            <h2>SDN PALUMBONSARI I</h2>
            <p>PENGUMUMAN HASIL ASAS 2026</p>
            <p>BAHASA INGGRIS • KELAS VI</p>
        </div>

        <div class="result-body">

            <div class="student">
                <span class="grade" id="gradeResult"></span>
                <h2 id="namaResult"></h2>
                <p id="kelasResult"></p>
            </div>

            <div class="score">
                <h1 id="nilaiResult">98</h1>
                <p>NILAI AKHIR</p>
                <span class="status" id="statusResult"></span>
            </div>

            <div class="stats">

                <div class="stat">
                    <h2 class="correct" id="benarResult"></h2>
                    <p>JAWABAN BENAR</p>
                </div>

                <div class="stat">
                    <h2 class="wrong" id="salahResult"></h2>
                    <p>JAWABAN SALAH</p>
                </div>

            </div>

            <div class="evaluation">

                <h4>Rincian Evaluasi</h4>

                <div class="eval-row">
                    <span>Jumlah soal</span>
                    <strong id="totalResult"></strong>
                </div>

                <div class="eval-row">
                    <span>Nomor soal salah</span>
                    <strong id="nomorResult"></strong>
                </div>

            </div>

            <div class="footer">
                Dokumen hasil evaluasi akademik siswa<br>
                ASAS Bahasa Inggris Tahun 2026<br>
                SDN Palumbonsari I
            </div>

        </div>
    </div>

    <button class="download" onclick="downloadResult()">
        DOWNLOAD HASIL (PNG)
    </button>

    <button class="back" onclick="backLogin()">
        KEMBALI
    </button>

</div>

</div>


<script>

// DATABASE CONTOH SISWA
// Nantinya data seluruh siswa dimasukkan di sini.

const database = [

    {
        nama: "SANDI PRAYOGI",
        kelas: "6A",
        grade: "A",
        nilai: 98,
        status: "Tuntas",
        benar: 38,
        salah: 2,
        total: 40,
        nomorSalah: "22, 23"
    }

];


// LOGIN SYSTEM

function login() {

    const kelas = document.getElementById("kelas").value;
    const nama = document.getElementById("nama").value.trim().toUpperCase();
    const grade = document.getElementById("grade").value;

    const error = document.getElementById("error");

    error.innerText = "";

    if (!kelas || !nama || !grade) {
        error.innerText = "Lengkapi semua data login terlebih dahulu.";
        return;
    }

    const siswa = database.find(item =>
        item.nama === nama &&
        item.kelas === kelas &&
        item.grade === grade
    );

    if (!siswa) {
        error.innerText = "Data tidak ditemukan. Periksa kembali identitas Anda.";
        return;
    }

    // TAMPILKAN HASIL

    document.getElementById("namaResult").innerText = siswa.nama;
    document.getElementById("kelasResult").innerText = "Kelas " + siswa.kelas;
    document.getElementById("gradeResult").innerText = "GRADE AKADEMIK " + siswa.grade;

    document.getElementById("nilaiResult").innerText = siswa.nilai;
    document.getElementById("statusResult").innerText = siswa.status;

    document.getElementById("benarResult").innerText = siswa.benar;
    document.getElementById("salahResult").innerText = siswa.salah;

    document.getElementById("totalResult").innerText = siswa.total + " Soal";
    document.getElementById("nomorResult").innerText = siswa.nomorSalah;

    document.getElementById("loginPage").classList.add("hidden");
    document.getElementById("resultPage").classList.remove("hidden");

}


// DOWNLOAD HASIL MENJADI PNG

function downloadResult() {

    const card = document.getElementById("resultCard");

    html2canvas(card, {
        scale: 3,
        backgroundColor: "#ffffff",
        useCORS: true
    }).then(canvas => {

        const link = document.createElement("a");

        link.download = "Hasil-ASAS-Sandi-Prayogi.png";
        link.href = canvas.toDataURL("image/png");

        link.click();

    });

}


// KEMBALI KE LOGIN

function backLogin() {

    document.getElementById("resultPage").classList.add("hidden");
    document.getElementById("loginPage").classList.remove("hidden");

    document.getElementById("nama").value = "";
    document.getElementById("kelas").value = "";
    document.getElementById("grade").value = "";

}

</script>

</body>
</html>

