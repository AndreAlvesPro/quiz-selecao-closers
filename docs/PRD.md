# PRD — Quiz de seleção de closers

> **PRD = Documento de Requisitos do Produto.** É a ficha do seu app, com as regras escritas antes do código.
> A IA lê este arquivo antes de qualquer tarefa. O que não estiver decidido, marque como **[A DEFINIR]**: não deixe a IA inventar.

---

## 1. Ficha do app

**Frase da tarefa principal** (uma só):
O **estrategista** envia o link do quiz e sai com **a nota de cada candidato a closer, para decidir quem chamar para a ligação de teste**.

| Campo | Resposta |
|---|---|
| Problema | Difícil saber, antes de contratar, se o closer usa os gatilhos certos e sabe quebrar objeções. |
| Quem usa | O estrategista (admin: cadastra as situações, envia o link e vê os resultados). O candidato responde sozinho pelo link e não vê a nota dos outros. |
| Tarefa principal | A frase de cima. |
| Deu certo quando | O estrategista consegue escolher quem chamar para a ligação olhando só o resultado do quiz, sem precisar reler cada resposta. |

---

## 2. O que fica pra depois

O que **não** entra nesta versão. A IA não deve construir nada desta lista.

- Ligação de teste com IA (role-play por voz): exige voz em tempo real, chave de API e gravação. Por enquanto o estrategista faz a ligação ao vivo.
- Detector de IA "inteligente": nenhum é confiável e pode acusar inocente. Nesta versão, só sinais simples.
- Login de candidato, currículo e CPF: dado pessoal que o quiz não precisa.
- Os outros 3 jogos e animações.
- Ranking público entre candidatos.
- Resposta em texto livre corrigida por IA (entra junto com a ligação de teste).

**Entra agora:** cadastro das situações de venda com a resposta esperada; candidato abre o link, informa nome e WhatsApp e responde uma situação por vez, escolhendo uma alternativa (múltipla escolha); nota automática por candidato; sinais simples de uso de IA (tempo por resposta, saiu da aba, copiou o texto da situação); tela do estrategista com candidatos, nota e sinais.

---

## 3. Dicionário do app

De 5 a 10 palavras, cada uma com **um só sentido**.

| Palavra | O que significa neste app |
|---|---|
| Estrategista | Quem cadastra as situações, envia o link e vê os resultados. Só ele mexe no quiz. |
| Candidato | Quem disputa a vaga de closer. Responde pelo link e não vê nada de outros candidatos. |
| Situação | Uma cena de venda: uma objeção do cliente ou um momento de usar um gatilho. |
| Alternativa | Uma das opções de resposta de uma situação (múltipla escolha). |
| Resposta esperada | A alternativa que o estrategista considera certa para a situação. |
| Nota | A pontuação final do candidato, calculada sozinha pelos acertos. Valor de cada acerto: [A DEFINIR]. |
| Sinal de IA | Indício para o estrategista olhar (resposta rápida demais, saiu da aba, copiou o texto da situação). Não é prova e não reprova ninguém sozinho. |
| Ligação de teste | A conversa ao vivo que o estrategista faz com quem passou no quiz. Fora do app nesta versão. |

---

## 4. Mapa de dados

Cada dado que o app guarda. Se o app funciona sem um dado, ele não entra aqui.

| Dado | Quem cria | Quem vê | Quem edita | Sensível? |
|---|---|---|---|---|
| Situações e alternativas | Estrategista | Estrategista; o candidato vê só a situação e as alternativas | Estrategista | Não |
| Resposta esperada | Estrategista | **Só o estrategista**. Nunca pode chegar ao navegador do candidato. | Estrategista | Não |
| Nome do candidato | Candidato, ao abrir o link | Só o estrategista | Ninguém | Pessoal |
| WhatsApp do candidato | Candidato, ao abrir o link | Só o estrategista | Ninguém | Pessoal |
| Respostas do candidato | Candidato | Só o estrategista | Ninguém | Pessoal |
| Nota | O app, ao terminar | Só o estrategista | Ninguém | Pessoal |
| Sinais de IA | O app, durante o quiz | Só o estrategista | Ninguém | Pessoal |

Nenhum dado sensível da LGPD (art. 5º, II). Como o candidato responde de outro aparelho, os dados ficam num servidor e a tela do estrategista precisa de proteção de acesso. Qualquer chave ou senha fica só no servidor e no `.env`.

---

## 5. Plano em etapas

Passos pequenos, cada um testável sozinho.

1. O estrategista cadastra as situações, as alternativas e a resposta esperada.
2. O candidato abre o link, lê o aviso de privacidade e informa nome e WhatsApp.
3. O candidato responde uma situação por vez, e o app registra os sinais de IA.
4. O app calcula a nota no servidor, sem nunca mandar a resposta esperada para o navegador.
5. O estrategista vê a lista de candidatos com nota e sinais, e chama os melhores pelo WhatsApp.
6. Verificação das regras: o candidato não vê a resposta esperada nem dados de outros, e a tela do estrategista só abre para ele.

Protótipo da missão (18/12): etapas 1 a 4 em HTML, só no navegador, sem servidor ainda.

---

## Pontos [A DEFINIR]

Perguntas que ainda precisam de resposta (sua ou do cliente).

- Quanto vale cada acerto? Todas as situações valem igual?
- Qual nota mínima para chamar o candidato para a ligação de teste?
- O que conta como "rápido demais" no sinal de IA?
- Em quanto tempo os dados de quem não passou são apagados?
- Texto do aviso ao candidato: para que o nome e o WhatsApp serão usados (LGPD).
- Onde os dados ficam guardados (qual servidor ou serviço) e como o estrategista entra na tela dele.
