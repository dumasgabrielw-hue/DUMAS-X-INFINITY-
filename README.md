# DUMAS-X-INFINITY-
DUMAS X INFINITY 👑 TUP_UP JEUX, PRODUITS ET SERVICES
file_00000000e9b481f5940db0d6d4ba55ad.png

<section id="account" class="hidden">
  <h2>👑 KREYE KONT DUMAS X INFINITY</h2>

  <input id="name" type="text" placeholder="Non konplè ou">
  <input id="phone" type="tel" placeholder="Nimewo telefòn ou">
  <input id="email" type="email" placeholder="Adrès Gmail ou">

  <button onclick="register()">Kreye kont</button>

  <div class="notice">
    Balans: <b id="balance">0 HTG</b>
  </div>

  <p id="accountMsg"></p>
</section>

<script>
function register(){
  const name = document.getElementById("name").value.trim();
  const phone = document.getElementById("phone").value.trim();
  const email = document.getElementById("email").value.trim();

  if(!name || !phone || !email){
    alert("Tanpri ranpli tout chan yo.");
    return;
  }

  if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){
    alert("Tanpri antre yon adrès Gmail ki valid.");
    return;
  }

  const account = {
    name: name,
    phone: phone,
    email: email
  };

  localStorage.setItem("dx_account", JSON.stringify(account));

  document.getElementById("accountMsg").innerHTML =
    "✅ Kont ou kreye avèk siksè! Byenveni " + name;

  document.getElementById("balance").textContent = "0 HTG";
}
</script>
