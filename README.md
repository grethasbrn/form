
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Form Taylor Swift</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, sans-serif;
    background-color: #eef5ff;
    padding: 35px;
}

h1 {
    text-align: center;
    color: #1e4fd6;
    margin-bottom: 15px;
    text-transform: uppercase;
}

.foto-taylor {
    text-align: center;
    margin-bottom: 20px;
}

.foto-taylor img {
    width: 200px;
    border-radius: 10px;
    border: 3px solid #1e4fd6;
}

form {
    background: #fff;
    padding: 20px;
    max-width: 950px;
    margin: auto;
    border-radius: 8px;
}

fieldset {
    background: #e6efff;
    border: 2px solid #1e4fd6;
    border-radius: 6px;
    margin-bottom: 25px;
    padding: 15px;
}

legend {
    color: #1e4fd6;
    font-weight: bold;
    font-size: 18px;
}

table {
    width: 100%;
    border-collapse: collapse;
}

table tr {
    height: 45px;
}

.kiri {
    width: 220px;
    font-size: 15px;
}

.titik {
    width: 15px;
    text-align: center;
}

.kanan {
    width: 300px;
    height: 32px;
    border-radius: 5px;
    border: 1px solid #1e4fd6;
    padding: 0 8px;
    font-size: 14px;
}

textarea.kanan {
    height: 90px;
    padding-top: 5px;
}

.entah div {
    margin-bottom: 5px;
    font-size: 14px;
}

.note {
    font-size: 13px;
    color: #3a6edc;
}

.tempat_tombol {
    text-align: center;
    margin-top: 20px;
}

.tempat_tombol input {
    border: 2px solid #1e4fd6;
    border-radius: 5px;
    padding: 8px 25px;
    font-size: 15px;
    cursor: pointer;
    margin: 0 10px;
}

.kirim {
    background: #1e4fd6;
    color: white;
}

.reset {
    background: #e6efff;
    color: #1e4fd6;
}
</style>
</head>

<body>

<h1>Form Taylor Swift</h1>

<div class="foto-taylor">
    <a href="https://www.google.com/search?q=Taylor+Swift" target="_blank">
        <img src="https://www.rollingstone.com/wp-content/uploads/2023/03/taylor-swift-new-songs.jpg">
    </a>
</div>

<form>

<fieldset>
<legend>Data Pribadi</legend>
<table>
<tr>
    <td class="kiri">Nama Lengkap</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="text" required></td>
</tr>
<tr>
    <td class="kiri">Username</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="text" required></td>
</tr>
<tr>
    <td class="kiri">Email</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="email" required></td>
</tr>
<tr>
    <td class="kiri">Password</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="password" required></td>
</tr>
<tr>
    <td class="kiri">Tanggal Lahir</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="date"></td>
</tr>
<tr>
    <td class="kiri">Jenis Kelamin</td>
    <td class="titik">:</td>
    <td class="entah">
        <div><input type="radio" name="jk"> Laki-laki</div>
        <div><input type="radio" name="jk"> Perempuan</div>
    </td>
</tr>
<tr>
    <td class="kiri">No. Telepon</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="tel"></td>
</tr>
<tr>
    <td class="kiri">Alamat</td>
    <td class="titik">:</td>
    <td><textarea class="kanan"></textarea></td>
</tr>
</table>
</fieldset>

<fieldset>
<legend>Data Swiftie</legend>
<table>
<tr>
    <td class="kiri">Sejak Tahun Menjadi Swiftie</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="number"></td>
</tr>
<tr>
    <td class="kiri">Album Favorit</td>
    <td class="titik">:</td>
    <td>
        <select class="kanan">
            <option disabled selected>Pilih Album</option>
            <option>Fearless</option>
            <option>Red</option>
            <option>1989</option>
            <option>Reputation</option>
            <option>Lover</option>
            <option>Folklore</option>
            <option>Evermore</option>
            <option>Midnights</option>
        </select>
    </td>
</tr>
<tr>
    <td class="kiri">Lagu Favorit</td>
    <td class="titik">:</td>
    <td><input class="kanan" type="text"></td>
</tr>
<tr>
    <td class="kiri">Era Favorit</td>
    <td class="titik">:</td>
    <td class="entah">
        <div><input type="checkbox"> Red Era</div>
        <div><input type="checkbox"> 1989 Era</div>
        <div><input type="checkbox"> Reputation Era</div>
        <div><input type="checkbox"> Lover Era</div>
        <div><input type="checkbox"> Folklore Era</div>
    </td>
</tr>
<tr>
    <td class="kiri">Pernah Ikut Konser?</td>
    <td class="titik">:</td>
    <td class="entah">
        <div><input type="radio" name="konser"> Pernah</div>
        <div><input type="radio" name="konser"> Belum Pernah</div>
    </td>
</tr>
<tr>
    <td class="kiri">Alasan Menyukai Taylor Swift</td>
    <td class="titik">:</td>
    <td><textarea class="kanan"></textarea></td>
</tr>
</table>
</fieldset>

<div class="tempat_tombol">
    <input class="kirim" type="submit" value="Submit">
    <input class="reset" type="reset" value="Reset">
</div>

</form>

</body>
</html>
