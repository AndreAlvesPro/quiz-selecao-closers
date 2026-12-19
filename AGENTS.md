# Regras do projeto · Quiz de seleção de closers

1. Antes de qualquer tarefa, leia `docs/PRD.md`. Ele é a fonte da verdade.
2. Tarefa principal: o estrategista envia o link do quiz e sai com a nota de cada candidato a closer, para decidir quem chamar para a ligação de teste. Toda decisão serve a ela.
3. Não construa nada da lista "O que fica pra depois": ligação de teste com IA, detector de IA "inteligente", login de candidato, currículo, CPF, outros jogos, animações, ranking público, resposta em texto livre corrigida por IA.
4. Não guarde nenhum dado fora do "Mapa de dados". Respeite quem vê e quem edita cada dado.
5. A resposta esperada nunca vai para o navegador do candidato. A nota é calculada no servidor.
6. O candidato não vê nada de outros candidatos. Nome, WhatsApp, respostas, nota e sinais de IA são vistos só pelo estrategista.
7. A tela do estrategista só abre para ele. Ninguém edita respostas, nota ou sinais depois de gravados.
8. Sinal de IA é só indício para o estrategista olhar. O app nunca reprova ninguém sozinho por causa dele.
9. Use as palavras do "Dicionário do app" com o sentido que está lá: estrategista, candidato, situação, alternativa, resposta esperada, nota, sinal de IA, ligação de teste.
10. Se algo estiver marcado como [A DEFINIR], pergunte antes de decidir. Não invente.
11. Siga o "Plano em etapas": uma etapa por vez. No fim de cada uma, mostre o que mudou e como testar.
12. Chaves, senhas e tokens só no arquivo `.env`. Nunca no código, nunca no navegador, nunca no GitHub.
13. Responda em português do Brasil, explicando o porquê das decisões.
