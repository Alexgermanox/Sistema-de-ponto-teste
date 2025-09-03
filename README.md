<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ponto Online</title>
<style>
body{ font-family: Arial; padding: 15px; max-width: 500px; margin:auto;}
input, button, select{display:block; width:100%; margin:8px 0; padding:8px; font-size:16px;}
button{background-color:#007bff; color:white; border:none; cursor:pointer;}
button:disabled{background-color:#aaa;}
.escondido{display:none;}
</style>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script>
const firebaseConfig = {
  apiKey: "AIzaSyARo0Y8mYxQ-hii7QxBhgyIg7UpC3ROtU8",
  authDomain: "sistema-de-pontos-teste.firebaseapp.com",
  projectId: "sistema-de-pontos-teste",
  storageBucket: "sistema-de-pontos-teste.appspot.com",
  messagingSenderId: "241426071440",
  appId: "1:241426071440:web:a919e801b875f139b6bd15",
  measurementId: "G-VKNTNDJK14"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();
</script>
</head>
<body>

<!-- Tela de Login -->
<div id="login">
<h2>Login</h2>
<input id="email" placeholder="Email">
<input id="senha" type="password" placeholder="Senha">
<button onclick="login()">Entrar</button>
</div>

<!-- Tela do Chefe -->
<div id="chefe" class="escondido">
<h2>Chefe – Painel</h2>

<h3>Cadastrar Local</h3>
<input id="nomeLocal" placeholder="Nome do local">
<input id="enderecoLocal" placeholder="Endereço">
<input id="raioLocal" type="number" value="50" placeholder="Raio em metros">
<button onclick="salvarLocal()">Salvar Local</button>
<div id="listaLocais"></div>

<h3>Cadastrar Novo Usuário</h3>
<input id="cadEmail" placeholder="Email">
<input id="cadSenha" type="password" placeholder="Senha">
<select id="cadTipo">
  <option value="funcionario">Funcionário</option>
  <option value="chefe">Chefe</option>
</select>
<button onclick="cadastrarUsuario()">Cadastrar Usuário</button>

<button onclick="logout()">Sair</button>
</div>

<!-- Tela do Funcionário -->
<div id="funcionario" class="escondido">
<h2>Funcionário – Bater Ponto</h2>
<button id="botaoPonto" disabled onclick="baterPonto()">Bater Ponto</button>
<p id="status">Aproxime-se do local autorizado.</p>
<button onclick="logout()">Sair</button>
</div>

<script>
/* Login */
function login(){
  const email = document.getElementById('email').value;
  const senha = document.getElementById('senha').value;
  auth.signInWithEmailAndPassword(email, senha)
  .then(u=>{
    db.collection('usuarios').doc(u.user.uid).get().then(doc=>{
      if(doc.exists){
        const tipo = doc.data().tipo;
        document.getElementById('login').classList.add('escondido');
        if(tipo === 'chefe'){
          document.getElementById('chefe').classList.remove('escondido');
          carregarLocais();
        } else {
          document.getElementById('funcionario').classList.remove('escondido');
          setInterval(verificarLocal,5000);
        }
      } else {
        alert("Usuário sem perfil.");
      }
    });
  })
  .catch(e=>alert("Erro: "+e.message));
}

function logout(){
  auth.signOut();
  document.getElementById('login').classList.remove('escondido');
  document.getElementById('chefe').classList.add('escondido');
  document.getElementById('funcionario').classList.add('escondido');
}

/* Cadastro de usuário (somente chefe) */
function cadastrarUsuario(){
  const email = document.getElementById('cadEmail').value;
  const senha = document.getElementById('cadSenha').value;
  const tipo = document.getElementById('cadTipo').value;

  auth.createUserWithEmailAndPassword(email, senha)
  .then(userCred=>{
    return db.collection('usuarios').doc(userCred.user.uid).set({tipo});
  })
  .then(()=> alert("Usuário cadastrado com sucesso!"))
  .catch(e=>alert("Erro ao cadastrar usuário: "+e.message));
}

/* Chefe – cadastrar locais */
function salvarLocal(){
  const nome = document.getElementById('nomeLocal').value;
  const endereco = document.getElementById('enderecoLocal').value;
  const raio = parseInt(document.getElementById('raioLocal').value);

  fetch(`https://maps.googleapis.com/maps/api/geocode/json?address=${encodeURIComponent(endereco)}&key=SUA_CHAVE_API`)
  .then(r=>r.json())
  .then(data=>{
    if(data.results.length === 0){alert("Endereço não encontrado"); return;}
    const lat = data.results[0].geometry.location.lat;
    const lng = data.results[0].geometry.location.lng;
    db.collection('locais').add({nome,endereco,latitude:lat,longitude:lng,raio});
    alert("Local cadastrado!");
    carregarLocais();
  });
}

function carregarLocais(){
  db.collection('locais').get().then(snapshot=>{
    const lista = document.getElementById('listaLocais');
    lista.innerHTML = "<h3>Locais cadastrados:</h3>";
    snapshot.forEach(doc=>{
      const l = doc.data();
      lista.innerHTML += `<p>${l.nome} - ${l.endereco} - Raio: ${l.raio}m</p>`;
    });
  });
}

/* Funcionário – bater ponto */
function verificarLocal(){
  if(!navigator.geolocation){alert("GPS não suportado"); return;}
  navigator.geolocation.getCurrentPosition(pos=>{
    const lat = pos.coords.latitude;
    const lon = pos.coords.longitude;
    db.collection('locais').get().then(snapshot=>{
      let pode = false;
      let localAtual = null;
      snapshot.forEach(doc=>{
        const l = doc.data();
        const d = getDistance(lat, lon, l.latitude, l.longitude);
        if(d <= l.raio){pode=true; localAtual=l.nome;}
      });
      document.getElementById('botaoPonto').disabled = !pode;
      document.getElementById('status').innerText = pode ? "Você está no local autorizado: "+localAtual : "Aproxime-se do local autorizado.";
    });
  });
}

function getDistance(lat1, lon1, lat2, lon2){
  const R = 6371e3;
  const φ1 = lat1*Math.PI/180, φ2 = lat2*Math.PI/180;
  const Δφ = (lat2-lat1)*Math.PI/180;
  const Δλ = (lon2-lon1)*Math.PI/180;
  const a = Math.sin(Δφ/2)**2 + Math.cos(φ1)*Math.cos(φ2)*Math.sin(Δλ/2)**2;
  const c = 2*Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R*c;
}

function baterPonto(){
  navigator.geolocation.getCurrentPosition(pos=>{
    const dados = {
      usuario: auth.currentUser.email,
      hora: new Date().toISOString(),
      latitude: pos.coords.latitude,
      longitude: pos.coords.longitude
    };
    db.collection('pontos').add(dados);
    alert("Ponto registrado com sucesso!");
  });
}

// Cria automaticamente o usuário chefe fixo (somente na primeira execução)
auth.signInWithEmailAndPassword("chefe@empresa.com","123456")
.catch(()=>{ 
  auth.createUserWithEmailAndPassword("chefe@empresa.com","123456")
  .then(u=>db.collection('usuarios').doc(u.user.uid).set({tipo:"chefe"}))
  .catch(()=>{});
});
</script>

</body>
</html>
