# coffeshop
<!DOCTYPE html>
<html>
<head>
    <title>web piti</title>
    <style>
    body { background-color: pink; text-align: center; }
  h1 { color: white; }
</style>
    </head>
<body>
    <h1>kedai piti</h1>
    <p>kedai makanan dan minuman.</p>
    <button onclick="sapa()">selamat datang di kedai piti</button>
<p id="pesan"></p>
    <div id="menu"></div>
<p>Belanja min. Rp75.000 diskon 8%</p>
<div id="ringkasan"></div>
<div class="baris"><span>Uang dibayar (Rp)</span><input id="bayar" type="number" min="0"></div>
<button id="tombol">Bayar</button>
<button id="reset">Transaksi baru</button>
<pre id="struk"></pre>
<script>
const MENU=[["Kopi Susu",18000],["Kopi Hitam",12000],["Teh Manis",8000],["Es Jeruk",10000],["Coklat Panas",15000],["Roti Bakar",15000],["Nasi Goreng",22000],["Mie Goreng",20000],["Pisang Goreng",12000],["Kentang Goreng",14000]];
const $=id=>document.getElementById(id);
const rp=n=>"Rp"+n.toLocaleString("id-ID");

MENU.forEach(([nama,harga],i)=>{
  if(i===0) $("menu").innerHTML+="<h3>Minuman</h3>";
  if(i===5) $("menu").innerHTML+="<h3>Makanan</h3>";
  $("menu").innerHTML+=`<div class="baris"><span>${nama}</span><span>${rp(harga)}</span><input id="q${i}" type="number" min="0" step="1" value="0"></div>`;
});

function hitung(){
  let total=0, item="";
  MENU.forEach(([nama,harga],i)=>{
    const j=Math.max(0,Math.floor(Number($("q"+i).value)||0));
    if(j){ total+=harga*j; item+=`${nama} ${j} x ${rp(harga)} = ${rp(harga*j)}\n`; }
  });
  const diskon=total>=75000?Math.floor(total*8/100):0;
  return {item,total,diskon,akhir:total-diskon};
}

function tampil(){
  const h=hitung();
  $("ringkasan").innerHTML=`<p>Total: ${rp(h.total)}<br>Diskon: ${rp(h.diskon)}<br><b>Harus dibayar: ${rp(h.akhir)}</b></p>`;
  $("struk").textContent="";
}

$("menu").addEventListener("input",tampil);
$("tombol").onclick=()=>{
  const h=hitung(), dibayar=Number($("bayar").value);
  if(!h.total) return $("struk").textContent="Belum ada pesanan.";
  if(dibayar<h.akhir) return $("struk").textContent="Uang kurang.";
  $("struk").textContent=`KEDAI PITI\n\n${h.item}\nTotal: ${rp(h.total)}\nDiskon: ${rp(h.diskon)}\nTotal bayar: ${rp(h.akhir)}\nDibayar: ${rp(dibayar)}\nKembalian: ${rp(dibayar-h.akhir)}\n\nTerima kasih sudah berbelanja!`;
};
$("reset").onclick=()=>{
  MENU.forEach((_,i)=>$("q"+i).value=0);
  $("bayar").value="";
  tampil();
};
tampil();
</script>
</body>
</html>
<script>
  function sapa() {
    document.getElementById("pesan").innerText = "enjoy the table!";
  };
</script>
</body>
</html>

