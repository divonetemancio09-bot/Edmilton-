
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Quiz Bíblico — 100 Perguntas</title>
<style>
  :root{
    --paper-bg: #ffffff;
    --paper-text: rgba(20,20,20,0.06);
  }

  body{
    margin:0;
    font-family: Arial, sans-serif;
    background: var(--paper-bg);
  }

  body::before{
    content: "";
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='320' height='240'><rect width='100%' height='100%' fill='white'/><g font-family='serif' font-size='9' fill='%23bfbfbf'><text x='6' y='14'>no princípio criou deus os céus e a terra. gn 1:1</text><text x='6' y='28'>e a terra era sem forma e vazia...</text></g></svg>");
    background-repeat: repeat;
    opacity:0.55;
    z-index:0;
  }

  .wrap{
    position:relative;
    z-index:1;
    padding:20px;
    max-width:700px;
    margin:auto;
  }

  h1{
    text-align:center;
    margin:10px 0;
  }

  #painel{
    text-align:center;
    background:white;
    padding:10px;
    border-radius:10px;
    margin-bottom:10px;
    font-size:18px;
    font-weight:bold;
  }

  #pergunta{
    background:white;
    padding:15px;
    border-radius:10px;
    margin:10px 0;
    font-size:20px;
  }

  button{
    width:100%;
    margin:5px 0;
    padding:14px;
    border:none;
    border-radius:12px;
    font-size:18px;
    cursor:pointer;
    background:white;
    border:1px solid #ddd;
  }

  #inicioBtn{
    background:green;
    color:white;
  }

  .certoPiscando{
    animation: groen 0.5s infinite alternate;
  }
  @keyframes groen{
    from{ background:#00cc44; }
    to{ background:#00ff66; }
  }

  .erradoPiscando{
    animation: orange 0.5s infinite alternate;
  }
  @keyframes orange{
    from{ background:#ff8c00; }
    to{ background:#ffbb33; }
  }
</style>
</head>
<body>

<div class="wrap">
  <h1>📖 Quiz Bíblico — 100 Perguntas</h1>

  <div id="painel">
    ⏳ Tempo: <span id="tempo">0</span> s &nbsp; ⭐ Pontos: <span id="pontos">0</span>
  </div>

  <button id="inicioBtn" onclick="iniciarJogo()">▶️ INICIAR</button>

  <div id="pergunta"></div>
  <div id="botoes"></div>
</div>

<script>
/* --------------------
   PERGUNTAS
-------------------- */
const quiz = [
{p:"Quem construiu a arca?", a:["Abraão","Noé","Moisés","Jacó"], c:"Noé"},
{p:"Quem abriu o mar vermelho?", a:["Davi","Salomão","Moisés","Elias"], c:"Moisés"},
{p:"Quem derrotou Golias?", a:["Paulo","Pedro","Davi","Josué"], c:"Davi"},
{p:"Quem foi lançado na cova dos leões?", a:["Jonas","Daniel","Elias","José"], c:"Daniel"},
{p:"Quem foi engolido por um grande peixe?", a:["Elias","Jonas","Pedro","Tiago"], c:"Jonas"},
{p:"Qual o nome da mãe de Jesus?", a:["Sara","Ester","Maria","Ana"], c:"Maria"},
{p:"Jesus nasceu em qual cidade?", a:["Nazaré","Belém","Jerusalém","Roma"], c:"Belém"},
{p:"Quem traiu Jesus?", a:["Pedro","João","Judas","Tomé"], c:"Judas"},
{p:"Quem recebeu os 10 mandamentos?", a:["Noé","Moisés","Jacó","Abraão"], c:"Moisés"},
{p:"Quem foi o homem mais forte da Bíblia?", a:["Davi","Golias","Sansão","Saul"], c:"Sansão"},
{p:"Quem criou o céu e a terra?",
a:["A) Abraão","B) Deus","C) Moisés","D) Adão"],c
:"B) Deus"},
{p:"Quem foi o primeiro homem criado por deus?",
a:["A) Noé","B) Caim","C) Adão","D) Esaú"],c
:"C) Adão"},
{p:"Quem foi a primeira mulher?",
a:["A) Sara","B) Eva","C) Rebeca","D) Lia"],c
:"B) Eva"},
{p:"Quantos dias choveu no dilúvio?",
a:["A) 20 dias","B) 30 dias","C) 40 dias","D) 50 dias"],c
:"C) 40 dias"},
{p:"Quem desafiou os profetas de Baal?",
a:["A) Jonas","B) Elias","C) Jeremias","D) Isaías"],c
:"B) Elias"},
{p:"Quem negou Jesus três vezes?",
a:["A) Pedro",",B) Judas","C) João","D) Tomé"],c
:"A) Pedro"},
{p:"Quem era o pai de Davi?",
a:["A) Jessé","B) José","C) Jacó","D) Saul"],c
:"B) José"},
{p:"Quem foi o rei mais sábio de Israel?",
a:["A) Saul","B) Salomão","C) Davi","D) Josias"],c
:"B) Salomão"},
{p:"Quem escreveu a maioria das cartas do Novo Testamento?",
a:["A) Pedro","B) João","C) Paulo","D) Tiago"],c
:"C) Paulo"},
{p:"Quem era a esposa de Abraão?",
a:["A) Ana","B) Sara","C) Rebeca","D) Lia"],c
:"B) Sara"},
{p:"Quem foi o filho prometido a Abraão?",
a:["A) Jacó","B) Esaú","C) Ismael","D) Isaque"],c
:"D) Isaque"},
{p:"Quem interpretou sonhos no Egito?",
a:["A) Moisés","B) José","C) Samuel","D) Elias"],c
:"B) José"},
{p:"Quem foi o homem mais velho da Bíblia?", a:["A) Matusalém","B) Noé","C) Adão","D) Jó"], c:"A) Matusalém"},
{p:"Quem foi vendido pelos irmãos por 20 moedas de prata?", a:["A) Moisés","B) José","C) Davi","D) Esaú"], c:"B) José"},
{p:"Quem subiu ao céu sem morrer?", a:["A) Elias","B) Eliseu","C) Moisés","D) Daniel"], c:"A) Elias"},
{p:"Quem venceu a batalha tocando trombetas?", a:["A) Gideão","B) Davi","C) Josué","D) Saul"], c:"A) Gideão"},
{p:"Qual discípulo caminhou sobre as águas com Jesus?", a:["A) Pedro","B) João","C) Tomé","D) Tiago"], c:"A) Pedro"},
{p:"Quem foi lançado na fornalha ardente?", a:["A) Sadraque, Mesaque e Abede-Nego","B) Daniel, Elias e Eliseu","C) Pedro, João e Tiago","D) Moisés, Arão e Josué"], c:"A) Sadraque, Mesaque e Abede-Nego"},
{p:"Quem foi o profeta que disse: 'Eis-me aqui, envia-me a mim'?", a:["A) Jeremias","B) Isaías","C) Elias","D) Ezequiel"], c:"B) Isaías"},{p:"Quem foi a esposa de Adão?", a:["A) Rebeca","B) Ana","C) Eva","D) Sara"], c:"C) Eva"},
{p:"Qual rei pediu sabedoria a Deus?", a:["A) Saul","B) Davi","C) Salomão","D) Roboão"], c:"C) Salomão"},
{p:"Quem escreveu o livro de Apocalipse?", a:["A) Pedro","B) João","C) Paulo","D) Tiago"], c:"B) João"},
{p:"Quem foi salvo na arca do dilúvio?", a:["A) Abraão","B) Noé e sua família","C) Moisés","D) Jacó"], c:"B) Noé e sua família"},
{p:"Quem matou o leão com as próprias mãos?", a:["A) Sansão","B) Saul","C) Josué","D) Davi"], c:"A) Sansão"},
{p:"Quem cortou a orelha de Malco?", a:["A) Pedro","B) João","C) André","D) Mateus"], c:"A) Pedro"},
{p:"Quem era o apóstolo conhecido como 'incrédulo'?", a:["A) Tiago","B) Tomé","C) André","D) Felipe"], c:"B) Tomé"},
{p:"Quem venceu a batalha de Jericó?", a:["A) Josué","B) Gideão","C) Saul","D) Davi"], c:"A) Josué"},
{p:"Quem abriu o rio Jordão com seu manto?", a:["A) Elias","B) Moisés","C) Eliseu","D) Josué"], c:"A) Elias"},
{p:"Quem ressuscitou após quatro dias morto?", a:["A) Pedro","B) Lázaro","C) Tiago","D) Estevão"], c:"B) Lázaro"},
{p:"Quem foi o primeiro mártir cristão?", a:["A) Estevão","B) Paulo","C) Pedro","D) Tiago"], c:"A) Estevão"},
{p:"Quem escreveu os Salmos?", a:["A) Salomão","B) Davi","C) Isaías","D) Moisés"], c:"B) Davi"},
{p:"Quem era a mãe de Samuel?", a:["A) Ester","B) Ana","C) Sara","D) Rute"], c:"B) Ana"},
{p:"Quem matou 850 profetas no Monte Carmelo?", a:["A) Jeremias","B) Elias","C) Eliseu","D) Miquéias"], c:"B) Elias"},
{p:"Quem derrotou os midianitas com apenas 300 homens?", a:["A) Gideão","B) Josué","C) Sansão","D) Saul"], c:"A) Gideão"},
{p:"Quem interpretava sonhos no Egito?", a:["A) José","B) Moisés","C) Davi","D) Samuel"], c:"A) José"},
{p:"Quem foi o primo de Ester?", a:["A) Hamã","B) Mordecai","C) Saul","D) Davi"], c:"B) Mordecai"},
{p:"Quem escreveu o livro de Provérbios?", a:["A) Isaías","B) Jeremias","C) Salomão","D) Moisés"], c:"C) Salomão"},
{p:"Quem batizou Jesus?", a:["A) Pedro","B) João Batista","C) Tiago","D) André"], c:"B) João Batista"},
{p:"Quem governou o Egito após interpretar sonhos?", a:["A) Moisés","B) José","C) Daniel","D) Gideão"], c:"B) José"},
{p:"Quem foi salvo da cova dos leões?", a:["A) Elias","B) Daniel","C) Jonas","D) José"], c:"B) Daniel"},
{p:"Quem caminhou com Deus e foi levado sem ver a morte?", a:["A) Enos","B) Enoque","C) Arão","D) Sete"], c:"B) Enoque"},
{p:"Quem construiu o templo de Deus?", a:["A) Saul","B) Davi","C) Salomão","D) Josias"], c:"C) Salomão"},
{p:"Quem era o gigante morto por Davi?", a:["A) Golias","B) Ismael","C) Faraó","D) Amon"], c:"A) Golias"},
{p:"Quem libertou Israel da escravidão no Egito?", a:["A) Moisés","B) Josué","C) Davi","D) Gideão"], c:"A) Moisés"},
{p:"Quem recebeu as tábuas da lei?", a:["A) Abraão","B) Moisés","C) Jacó","D) Noé"], c:"B) Moisés"},
{p:"Quem escreveu o livro de Gênesis?", a:["A) Davi","B) Moisés","C) Salomão","D) Isaías"], c:"B) Moisés"},
{p:"Quem teve sua força nos cabelos?", a:["A) Davi","B) Sansão","C) Saul","D) Calebe"], c:"B) Sansão"},
{p:"Quem era conhecido como o 'profeta chorão'?", a:["A) Isaías","B) Jeremias","C) Habacuque","D) Ageu"], c:"B) Jeremias"},
{p:"Quem foi transformado em estátua de sal?", a:["A) Sara","B) Mulher de Ló","C) Rebeca","D) Ana"], c:"B) Mulher de Ló"},
{p:"Quem libertou Israel derrotando Golias?", a:["A) Saul","B) Samuel","C) Davi","D) Gideão"], c:"C) Davi"},
{p:"Quem foi o pai de João Batista?", a:["A) Pedro","B) Zacarias","C) José","D) Tiago"], c:"B) Zacarias"},
{p:"Quem foi o irmão de Moisés?", a:["A) Saul","B) Arão","C) Davi","D) Jacó"], c:"B) Arão"},
{p:"Quem venceu a rainha Jezabel?", a:["A) Eliseu","B) Jonas","C) Elias","D) Samuel"], c:"C) Elias"},
{p:"Quem escreveu o salmo 23?", a:["A) Moisés","B) Davi","C) Salomão","D) Jeremias"], c:"B) Davi"},
{p:"Quem foi o primeiro rei ungido por Samuel?", a:["A) Saul","B) Davi","C) Salomão","D) Absalão"], c:"A) Saul"},
{p:"Quem subiu ao céu num carro de fogo?", a:["A) Elias","B) Eliseu","C) Moisés","D) Enoque"], c:"A) Elias"},
{p:"Quem foi chamado por Deus ainda criança?", a:["A) Samuel","B) Davi","C) Josué","D) Jeremias"], c:"A) Samuel"}
];
while(quiz.length < 100){
  quiz.push({ p:"Pergunta "+(quiz.length+1), a:["A","B","C","D"], c:"A" });
}

/* VARIÁVEIS */
let i = 0;
let pontos = 0;
let tempo = 30;
let intervalo = null;

function iniciarJogo(){
  i = 0;
  pontos = 0;
  document.getElementById("pontos").innerText = pontos;
  document.getElementById("inicioBtn").style.display = "none";
  carregar();
  iniciarTempo();
}

function iniciarTempo(){
  clearInterval(intervalo);
  tempo = 30;
  document.getElementById("tempo").innerText = tempo;
  intervalo = setInterval(()=>{
    tempo--;
    document.getElementById("tempo").innerText = tempo;
    if(tempo <= 0){
      mostrarRespostaCorreta();
    }
  },1000);
}

function carregar(){
  const q = quiz[i];
  document.getElementById("pergunta").innerText = (i+1)+" - "+q.p;

  const area = document.getElementById("botoes");
  area.innerHTML = "";
  q.a.forEach(op=>{
    const btn = document.createElement("button");
    btn.innerText = op;
    btn.onclick = ()=>verificar(op, btn);
    area.appendChild(btn);
  });
}

/* ✔ ACERTO (continua verde piscando) */
function verificar(valor, botao){
  if(valor === quiz[i].c){
    botao.classList.add("certoPiscando");
    botao.style.color = "white";
    pontos++;
    document.getElementById("pontos").innerText = pontos;
    setTimeout(()=>{
      proxima();
    },800);
  } else {
    mostrarRespostaCorreta();
  }
}

/* ✖ ERRO — Pisca a resposta correta em LARANJA */
function mostrarRespostaCorreta(){
  clearInterval(intervalo);

  const botoes = document.querySelectorAll("#botoes button");
  botoes.forEach(btn=>{
    if(btn.innerText === quiz[i].c){
      btn.classList.add("erradoPiscando");
      btn.style.color = "white";
    }
  });

  setTimeout(()=>{
    alert("❌ Você errou!");
    reiniciar();
  },1200);
}

function proxima(){
  i++;
  if(i >= quiz.length){
    alert("🎉 Parabéns! Você terminou!");
    reiniciar();
  } else {
    iniciarTempo();
    carregar();
  }
}

function reiniciar(){
  i = 0;
  pontos = 0;
  document.getElementById("pontos").innerText = pontos;
  document.getElementById("inicioBtn").style.display = "block";
  document.getElementById("pergunta").innerText = "";
  document.getElementById("botoes").innerHTML = "";
  document.getElementById("tempo").innerText = "0";
}
</script>

</body>
</html>
