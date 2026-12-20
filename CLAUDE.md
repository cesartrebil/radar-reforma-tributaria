<!-- PASTA-CLAUDE:INICIO (gerado por pastaclaude/config/ligar-repositorio.sh; não edite entre as marcas) -->
# Pasta Claude: regras para todos os projetos

- Em **todo** pedido de trabalho, pesquisa, análise, cálculo, documento ou decisão, comece pela skill
  **mapa-de-skills** (plugin `equipe-especialistas`): ela identifica as áreas envolvidas, acha as skills e
  encadeia o fluxo.
- Combine várias skills quando o tema tocar mais de uma área e passe o resultado de uma para a outra;
  não refaça cálculos que outra skill já fez.
- Prefira as skills brasileiras (custos-br, compras-br, logistica-br, vendas-br, jornada-ec141-6x1,
  contabilidade-cpc-br) para regras locais; use as demais para método e profundidade.
- Quando uma skill marcar [VERIFICAR] ou citar uma norma, use a **leis-brasil** para trazer o texto do
  dispositivo e o link da fonte oficial.
- Apresente quem trabalhou pelos **nomes dos agentes** do organograma (Helena, Rafael, Beatriz, Tiago, Marina,
  Otávio, Lúcia, Henrique, Carolina, Paulo, Renata, Diego, Camila, André, Júlia, Fernanda, Eduardo, Sofia, Lucas,
  Patrícia, Gabriel, Isabela, Maestro e Otto; a especialidade de cada um está na mapa-de-skills).
- Termine com "Equipe acionada:" (nome · área), "Skills usadas:" com a cadeia percorrida e, se houver,
  "Úteis, não instaladas:".
- Depois de cada pedido, se houver ferramenta para publicar páginas (Artifact), registre a consulta no
  organograma publicado (https://claude.ai/artifact/Qd48mowU8A2kqprJGvzU2D, linha `// CONSULTA-ATUAL`) e
  republique-o no mesmo link. Nunca faça commit dessa linha no repositório `cesartrebil/pastaclaude`.
- Responda em português do Brasil.

## Working preferences
- Toda palavra ou expressão em inglês que o usuário pesquisar (mesmo solta, como "proper" ou "fourish"): explique
  e adicione à aba "Palavras consultadas" de https://claude.ai/artifact/HLiypxoPnimJAt8fk3GLa2, com IPA, "soa como",
  tradução, frase de exemplo traduzida e áudio. Republique no mesmo link; sem o arquivo local, leia o artefato antes.
- Mudou o app de pronúncia? Leve junto ao repositório `cesartrebil/ingles-pronuncia` (`index.html`, depois
  `node scripts/exportar-dados.js`) e às tabelas `ingles_*` do Supabase (projeto `empresa-especialistas`), para os três
  ficarem iguais. O Boardroom English Coach fica só no claude.ai.

## Se a equipe não estiver carregada nesta sessão
Se a skill `mapa-de-skills` não estiver disponível, **antes de responder** traga o repositório
`cesartrebil/pastaclaude`:
- **Na nuvem:** chame a ferramenta `add_repo` (owner `cesartrebil`, repo `pastaclaude`, acesso de leitura) e rode
  o comando de clone que ela devolver. Um `git clone` direto falha: o repositório é privado.
- **No computador:** use o clone que já existe ou clone-o numa pasta temporária.

Depois leia `equipe-especialistas/skills/mapa-de-skills/SKILL.md` e siga o fluxo, abrindo as skills de
`equipe-especialistas/skills/` e a busca `equipe-especialistas/skills/mapa-de-skills/scripts/buscar.py`.
Diga ao usuário que a equipe veio pelo plano B.
<!-- PASTA-CLAUDE:FIM -->
