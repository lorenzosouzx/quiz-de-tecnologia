# Plano de testes

Testes automatizados e manuais do Quiz de Tecnologia. Veja também o [README](README.md) e as [fontes](FONTES.md).

## Testes automatizados

Execute com Node.js:

```bash
node --test tests/quiz.test.cjs
```

**Resultado:** 13 testes aprovados (08/10/2026).

Cobertura:

- integridade das 35 perguntas e distribuição das respostas corretas (9, 9, 9 e 8 nas posições 1 a 4)
- modo estudo sem expiração e modo desafio com expiração
- clique no limite do prazo, mesmo com o intervalo atrasado
- cancelamento de temporizadores e eventos antigos ou repetidos
- resultados 0/5, 3/5 e 5/5 e reinício da partida
- foco no feedback e troca estudo → desafio → estudo
- sequência de acertos exclusiva do desafio

A suíte usa um DOM mínimo e relógio simulado. Ela valida a lógica, mas não substitui testes de renderização no navegador nem com leitor de tela.

## Gabarito para os testes manuais

Posições contadas de cima para baixo, de 1 a 4.

| Tema | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| Front-end | 3 | 1 | 4 | 2 | 3 |
| Back-end | 2 | 4 | 1 | 1 | 3 |
| Cibersegurança | 4 | 2 | 3 | 1 | 4 |
| Banco de Dados | 1 | 3 | 2 | 4 | 2 |
| QA | 3 | 4 | 1 | 2 | 1 |
| Dados | 2 | 1 | 4 | 3 | 2 |
| Vibe Coding e IA | 4 | 3 | 2 | 3 | 1 |

## Casos de teste manuais

| ID | Cenário | Passos | Resultado esperado | Status |
| --- | --- | --- | --- | --- |
| T01 | Servidor local | Abrir com Live Server e escolher Front-end | Sete temas, estilos carregados, pergunta com quatro alternativas | ✅ Aprovado |
| T02 | Abertura direta | Abrir `index.html` pelo gerenciador de arquivos (`file://`) | Jogo funciona sem servidor | ⏳ Pendente |
| T03 | Seleção e progresso | Jogar os sete temas até a 5ª pergunta | Conteúdo do tema e progresso de 1 a 5 | ✅ Aprovado |
| T04 | Acerto e erro | Front-end: responder P1 certo e P2 errado | Feedback correto, resposta certa destacada, alternativas bloqueadas | ✅ Aprovado |
| T05 | Pontuação 5/5 | Responder pelo gabarito em cada tema | "Você acertou 5 de 5" e mensagem máxima | ✅ Aprovado nos 7 temas |
| T06 | Pontuação 0/5 | Front-end: posições 1, 2, 1, 1, 1 | Todos os feedbacks de erro e resultado 0/5 | ✅ Aprovado |
| T07 | Pontuação mista | QA: posições 3, 1, 1, 2, 1 | Resultado 4/5 e "Quase lá" | ✅ Aprovado |
| T08 | Tempo esgotado | No desafio, não responder por mais de 10 s | "Tempo esgotado", resposta revelada, sem avanço automático | ✅ Aprovado |
| T09 | Cronômetro parado | Responder e esperar mais de 10 s sem avançar | Tela estável; próxima pergunta começa com 10 s | ✅ Aprovado |
| T10 | Clique duplo | Clique duplo na resposta e no avanço | Ponto contado uma vez, nenhuma pergunta pulada | ✅ Aprovado |
| T11 | Reinício | Terminar uma partida e começar outra | Pontos e sequência zerados, foco no tema anterior | ✅ Aprovado |
| T12 | Teclado | Jogar uma partida só com Tab e Enter | Foco visível e previsível do início ao resultado | ✅ Aprovado (Espaço e Shift+Tab pendentes) |
| T13 | Telas pequenas | Testar em 375×667 e 1528×651 | Sem rolagem horizontal, controles alcançáveis | ✅ Aprovado |
| T14 | Zoom de 200% | Ajustar o zoom do navegador para 200% | Conteúdo alcançável, sem sobreposição | ⏳ Pendente |
| T15 | Leitor de tela | Jogar T04 e T08 com leitor de tela | Feedback anunciado, cronômetro sem anúncios repetidos | ⏳ Pendente |
| T16 | Movimento reduzido | Ativar movimento reduzido no sistema | Animações suprimidas | ⏳ Pendente |
| T17 | Outros dispositivos | Repetir T03–T12 em outro navegador e no celular | Mesmo comportamento | ⏳ Pendente |
| T18 | Aba inativa | Deixar a pergunta em aba inativa por mais de 10 s | Pergunta expira, sem pontos nem avanço automático | ⏳ Pendente |

Ambiente dos testes aprovados: Microsoft Edge, servidor local (Live Server), 08/10/2026.

## Revisão das perguntas

As 35 perguntas foram revisadas para que cada uma tenha uma única resposta correta e distratores plausíveis. Também reduzi a pista de tamanho: o número de perguntas em que a resposta correta era a alternativa mais longa caiu de 31 para 11.

| Resposta correta | Antes | Depois |
| --- | --- | --- |
| Estritamente a mais longa | 31 | 11 |
| Empatada como mais longa | 0 | 3 |
| Menor que alguma alternativa | 4 | 21 |

## Pendências

- Abertura direta via `file://` (T02)
- Zoom de 200%, leitor de tela e movimento reduzido (T14–T16)
- Outros navegadores, celular físico e aba inativa (T17–T18)
- Navegação com Espaço e Shift+Tab (T12)
