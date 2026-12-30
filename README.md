# Quiz de Tecnologia

Quiz em português sobre sete áreas da tecnologia, feito com HTML, CSS e JavaScript puro. Criei o projeto para praticar front-end, aplicar técnicas de QA e colocar em prática o curso de Git da Microsoft Learn.

Roda direto no navegador, sem backend, sem dependências e sem etapa de build.

## Funcionalidades

- **7 temas e 35 perguntas**, com 5 perguntas por partida e 4 alternativas cada
- **Modo estudo** (padrão): sem cronômetro, com explicação depois de cada resposta
- **Modo desafio**: 10 segundos por pergunta, com contagem e barra de tempo
- Troca direta entre estudo e desafio no mesmo tema
- Feedback de acerto, erro ou tempo esgotado, sempre mostrando a resposta correta
- Sequência de acertos no desafio (a partir de 2 seguidos)
- Resultado final com pontuação e mensagem de desempenho
- Navegação completa por teclado e layout responsivo

## Temas

| Tema | Conteúdo |
| --- | --- |
| Front-end | HTML, CSS e interfaces |
| Back-end | Servidores, APIs e lógica |
| Cibersegurança | Proteção de dados e sistemas |
| Banco de Dados | SQL, NoSQL e armazenamento |
| QA | Testes e qualidade de software |
| Dados | Análise e ciência de dados |
| Vibe Coding e IA | Programação com apoio de inteligência artificial |

## Como funciona

| Acertos no desafio | Mensagem |
| --- | --- |
| 0 ou 1 | Continue praticando |
| 2 ou 3 | No caminho certo |
| 4 | Quase lá |
| 5 | Desafio perfeito |

No modo estudo, a partida termina com "Estudo concluído" e um convite para jogar o desafio do mesmo tema.

## Tecnologias e estrutura

| Arquivo | Responsabilidade |
| --- | --- |
| `index.html` | Estrutura da página e região de feedback |
| `style.css` | Visual, foco, responsividade e redução de movimento |
| `script.js` | Perguntas, estado do jogo, cronômetro, respostas e resultado |
| `tests/quiz.test.cjs` | Testes automatizados com `node:test` |
| `TESTES.md` | Plano de testes manuais e resultados |
| `FONTES.md` | Referências usadas para revisar as perguntas |

## Decisões técnicas

- **Cronômetro preciso:** cada pergunta guarda o instante de término com `performance.now()` e recalcula o tempo restante a cada 100 ms, sem depender só da contagem do intervalo.
- **Proteção contra clique duplo:** alternativas e botão de avanço ignoram cliques repetidos, e cada ação confere o identificador da pergunta e da partida.
- **Acessibilidade:** botões nativos, foco direcionado (título → alternativas → feedback → avanço), mensagens em texto além das cores, foco visível e respeito a `prefers-reduced-motion`.
- **Segurança básica:** todo texto é inserido com `textContent` e `createElement`, então perguntas e alternativas nunca são interpretadas como HTML.

## Qualidade e testes

- **13 testes automatizados** com `node:test`, DOM mínimo e relógio simulado: integridade das 35 perguntas, distribuição das respostas corretas, expiração do tempo, cliques repetidos, resultados 0/5, 3/5 e 5/5, reinício e foco.
- **Testes manuais no Edge:** partidas 5/5 nos sete temas, partida 0/5, resultado misto, partida inteira por teclado e telas de 375×667 e 1528×651.
- Plano completo, resultados e pendências em [TESTES.md](TESTES.md).

Para rodar os testes (requer Node.js):

```bash
node --test tests/quiz.test.cjs
```

## Como executar

Baixe o repositório e abra o `index.html` no navegador, ou use a extensão Live Server no VS Code (botão direito em `index.html` → "Open with Live Server").

## Próximos passos

- Testes com leitor de tela, zoom de 200%, celular físico e outros navegadores
- Tempo ajustável no desafio
- Embaralhamento de perguntas e prática focada nos erros
- Publicação online do jogo

## Autor

**Lorenzo de Souza Machado** · [LinkedIn](https://www.linkedin.com/in/lorenzosouzx/) · [GitHub](https://github.com/lorenzosouzx)
