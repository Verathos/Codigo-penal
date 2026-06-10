<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Código Penal da UGT – Edição Revisada 2026</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=IM+Fell+English:ital@0;1&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap');

  :root {
    --paper: #f5f0e8;
    --ink: #1a1208;
    --faded: #5a4a2e;
    --accent: #8b1a1a;
    --rule: #c4a96b;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: #2a2018;
    display: flex;
    justify-content: center;
    padding: 40px 16px;
    font-family: 'Crimson Text', Georgia, serif;
    min-height: 100vh;
  }

  .document {
    background: var(--paper);
    max-width: 720px;
    width: 100%;
    padding: 64px 72px;
    box-shadow: 0 8px 40px rgba(0,0,0,0.6), inset 0 0 80px rgba(196,169,107,0.08);
    position: relative;
  }

  /* paper texture via border */
  .document::before {
    content: '';
    position: absolute;
    inset: 10px;
    border: 1px solid var(--rule);
    pointer-events: none;
  }

  /* HEADER */
  .brasao {
    text-align: center;
    font-size: 48px;
    line-height: 1;
    margin-bottom: 8px;
  }

  .republic-label {
    text-align: center;
    font-size: 10px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--faded);
    margin-bottom: 24px;
  }

  .divider {
    border: none;
    border-top: 2px solid var(--rule);
    margin: 0 auto 6px;
    width: 100%;
  }
  .divider-thin {
    border: none;
    border-top: 1px solid var(--rule);
    margin: 0 auto 24px;
    width: 100%;
  }

  h1 {
    font-family: 'IM Fell English', Georgia, serif;
    font-size: 26px;
    text-align: center;
    color: var(--ink);
    letter-spacing: 1px;
    line-height: 1.3;
    margin: 20px 0 4px;
  }

  .subtitle {
    text-align: center;
    font-size: 13px;
    color: var(--faded);
    font-style: italic;
    margin-bottom: 6px;
  }

  .edition {
    text-align: center;
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--rule);
    margin-bottom: 28px;
  }

  /* PREAMBLE */
  .preamble {
    font-size: 13.5px;
    color: var(--faded);
    font-style: italic;
    text-align: justify;
    line-height: 1.7;
    margin-bottom: 32px;
    padding: 16px 20px;
    border-left: 3px solid var(--rule);
    background: rgba(196,169,107,0.07);
  }

  /* ARTICLES */
  .article {
    margin-bottom: 32px;
  }

  .article-header {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 8px;
  }

  .article-number {
    font-family: 'IM Fell English', Georgia, serif;
    font-size: 15px;
    color: var(--accent);
    font-weight: 600;
    white-space: nowrap;
    min-width: 110px;
  }

  .article-epigraph {
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--rule);
    font-style: normal;
  }

  .article-body {
    font-size: 15px;
    color: var(--ink);
    line-height: 1.75;
    text-align: justify;
  }

  .article-body strong {
    font-weight: 600;
    color: var(--accent);
  }

  .nota {
    margin-top: 8px;
    font-size: 12.5px;
    color: var(--faded);
    font-style: italic;
    padding-left: 14px;
    border-left: 2px solid var(--rule);
    line-height: 1.6;
  }

  .nota::before {
    content: '§ Nota do Legislador: ';
    font-weight: 600;
    font-style: normal;
    color: var(--accent);
  }

  .tag {
    display: inline-block;
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    background: var(--accent);
    color: var(--paper);
    padding: 1px 6px;
    margin-left: 8px;
    vertical-align: middle;
    font-family: 'Crimson Text', serif;
  }

  /* FOOTER */
  .footer {
    margin-top: 48px;
    border-top: 2px solid var(--rule);
    padding-top: 20px;
    text-align: center;
  }

  .footer p {
    font-size: 12px;
    color: var(--faded);
    font-style: italic;
    line-height: 1.8;
  }

  .seal {
    font-size: 32px;
    margin: 12px 0 4px;
  }

  .signatories {
    display: flex;
    justify-content: space-around;
    margin-top: 24px;
    flex-wrap: wrap;
    gap: 16px;
  }

  .signatory {
    text-align: center;
    min-width: 120px;
  }

  .sig-line {
    border-top: 1px solid var(--ink);
    margin-bottom: 4px;
    width: 120px;
  }

  .sig-name {
    font-size: 12px;
    color: var(--ink);
    font-weight: 600;
    letter-spacing: 1px;
    font-family: 'IM Fell English', serif;
  }

  .sig-role {
    font-size: 10px;
    color: var(--faded);
    font-style: italic;
  }

  @media (max-width: 600px) {
    .document { padding: 40px 28px; }
    .article-header { flex-direction: column; gap: 2px; }
  }
</style>
</head>
<body>
<div class="document">

  <div class="brasao">⚖️</div>
  <p class="republic-label">República Federativa da UGT — Ramo Legislativo</p>

  <hr class="divider">
  <hr class="divider-thin">

  <h1>CÓDIGO PENAL DA UGT</h1>
  <p class="subtitle">Lei Orgânica de Regulamentação das Condutas, Lealdades e Demais Atrocidades Grupais</p>
  <p class="edition">Edição Consolidada · 2024–2026</p>

  <hr class="divider">
  <hr class="divider-thin">

  <div class="preamble">
    Considerando que o grupo necessita de ordem, e que a ordem nunca foi o forte do grupo; considerando ainda que certas situações ocorridas no passado — cujos nomes não serão mencionados para preservar a saúde emocional dos envolvidos — exigiram regulamentação urgente; promulga-se o presente Código Penal, de cumprimento obrigatório sob pena de julgamento pelo Conselho, do qual ninguém sabe exatamente quem faz parte, mas todos concordam que existe.
  </div>

  <!-- ART 1 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 1.º / 2024</span>
      <span class="article-epigraph">Do Sigilo Ontológico</span>
    </div>
    <p class="article-body">
      É <strong>estritamente proibido</strong>, sob qualquer circunstância, meio de comunicação, estado de embriaguez ou ato falho, vazar o verdadeiro significado do nome da UGT. O infrator será encarado com profundo silêncio constrangedor por todos os membros presentes.
    </p>
    <p class="nota">A pergunta "Né, Matheus?" foi a faísca legislativa que originou este artigo. O Matheus sabe o que fez.</p>
  </div>

  <!-- ART 2 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 2.º / 2024</span>
      <span class="article-epigraph">Do Linchamento Institucional</span>
    </div>
    <p class="article-body">
      Qualquer <strong>vazamento de informações</strong> referentes aos membros ou às atividades do grupo da UGT sujeitará o infrator a linchamento, a ser executado de forma imediata, coletiva e com entusiasmo proporcional à gravidade da fofoca.
    </p>
    <p class="nota">A expressão "linchamento" é utilizada em sentido figurado. Provavelmente.</p>
  </div>

  <!-- ART 3 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 3.º / 2024</span>
      <span class="article-epigraph">Da Lógica Informacional Coletiva <span class="tag">Wesley</span></span>
    </div>
    <p class="article-body">
      Havendo conhecimento de segredo — seja de natureza grupal ou de ordem puramente pessoal — por parte de <strong>dois ou mais membros</strong> da UGT, fica este(s) obrigado(s) a compartilhar o teor do segredo com a totalidade do grupo, no menor prazo possível, preferencialmente no grupo do WhatsApp às 2h da manhã.
    </p>
    <p class="nota">Este artigo foi batizado em homenagem ao raciocínio peculiar do Wesley, cuja lógica interna ainda é objeto de estudo.</p>
  </div>

  <!-- ART 4 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 4.º / 2024</span>
      <span class="article-epigraph">Da Proteção ao Patrimônio Cultural</span>
    </div>
    <p class="article-body">
      Fica <strong>expressamente vedado</strong> retirar a bandoleira de qualquer membro que a esteja portando. A essa altura do campeonato, todos já sabem do que se trata. Quem não sabe, melhor não perguntar.
    </p>
    <p class="nota">A frase "A essa altura do campeonato?" está registrada como patrimônio imaterial da UGT.</p>
  </div>

  <!-- ART 5 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 5.º / 2024</span>
      <span class="article-epigraph">Da Primazia da Amizade sobre o Afeto <span class="tag">Matheus</span></span>
    </div>
    <p class="article-body">
      É <strong>expressamente proibido</strong> trair os próprios amigos em razão de interesse feminino. A amizade, sendo bem superior e mais duradoura que qualquer romance, prevalece sobre qualquer envolvimento de caráter afetivo-passageiro.
    </p>
    <p class="nota">Este artigo ficou conhecido como "A Lei do Matheus". Não cabe ao Código explicar o motivo. O Matheus sabe.</p>
  </div>

  <!-- ART 6 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 6.º / 2025</span>
      <span class="article-epigraph">Da Fidelidade nos Vínculos Românticos</span>
    </div>
    <p class="article-body">
      É <strong>terminantemente proibido</strong> trair a pessoa com quem o membro esteja se relacionando. Verificada a ocorrência de traição, o caso será submetido ao Conselho da UGT para julgamento sumário, com direito a defesa prévia e posterior execração pública.
    </p>
    <p class="nota">O Conselho reserva-se o direito de rir antes, durante e após o julgamento.</p>
  </div>

  <!-- ART 7 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 7.º / 2025</span>
      <span class="article-epigraph">Da Impugnação e Ampliação do Art. 5.º</span>
    </div>
    <p class="article-body">
      Fica <strong>impugnada a redação original</strong> do Art. 5.º/2024 no que tange à limitação de gênero, passando a vigorar a seguinte redação ampliada: é proibido trair o amigo independentemente do gênero da pessoa envolvida, desde que a motivação seja de natureza romântica. Amigo é amigo. Ponto final.
    </p>
    <p class="nota">A expressão "por causa de mulher" foi considerada restritiva demais para a amplitude criativa dos membros.</p>
  </div>

  <!-- ART 8 -->
  <div class="article">
    <div class="article-header">
      <span class="article-number">Art. 8.º / 2026</span>
      <span class="article-epigraph">Da Emenda Geral de Igualdade <span class="tag">Vigente</span></span>
    </div>
    <p class="article-body">
      <strong>Todas as leis anteriores</strong> que façam referência a gênero específico ficam automaticamente revisadas, passando a aplicar-se de forma igualitária a todos os gêneros. O fundamento jurídico desta emenda é simples, objetivo e irrefutável: <em>temos gays no grupo</em>.
    </p>
    <p class="nota">Esta é a emenda mais concisa e logicamente sólida da história legislativa da UGT. O Poder Constituinte agradece a clareza.</p>
  </div>

  <!-- FOOTER -->
  <div class="footer">
    <div class="seal">🔏</div>
    <p>
      Promulgado, revisado e constantemente questionado pelo Poder Legislativo da UGT.<br>
      Válido até que alguém faça algo que exija um novo artigo — o que, estatisticamente, deve ocorrer em breve.<br><br>
      <em>"Nem toda lei faz sentido. Mas toda lei da UGT tem uma história por trás."</em>
    </p>

    <div class="signatories">
      <div class="signatory">
        <div class="sig-line"></div>
        <div class="sig-name">O Conselho</div>
        <div class="sig-role">Juiz, Júri e Testemunha</div>
      </div>
      <div class="signatory">
        <div class="sig-line"></div>
        <div class="sig-name">Matheus</div>
        <div class="sig-role">Inspiração Involuntária</div>
      </div>
      <div class="signatory">
        <div class="sig-line"></div>
        <div class="sig-name">Wesley</div>
        <div class="sig-role">Lógica Especial</div>
      </div>
    </div>
  </div>

</div>
</body>
</html>
