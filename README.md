# 🎖️ Simulação de Classificação — Concurso Soldado PMCE 2025

Simulador interativo do resultado da Prova Objetiva do Concurso Público para **Soldado da Polícia Militar do Ceará (PMCE)** — Edital Nº 002/2025 · SSPDS/AESP.

🔗 **[Acesse a simulação aqui](https://github.com/sotero01/simulacao-pmce.git)**

---

## 📋 Sobre o projeto

Este projeto nasceu da necessidade de visualizar de forma clara e interativa **onde cada candidato está na fila de convocação**, considerando todas as regras do edital:

- ✅ Nota mínima obrigatória: **CB ≥ 20 pts** e **CE ≥ 30 pts** — quem não bate o mínimo em qualquer uma das provas está eliminado, independente da nota total
- 🟢 **Ampla Masculino** — 1.224 vagas (85% do bloco ampla)
- 🟢 **Ampla Feminino** — 216 vagas (15% garantido por lei para mulheres na ampla)
- 🟣 **Cotas** — 360 vagas (20% destinado a candidatos negros, homens e mulheres competem juntos, sem sub-cota feminina dentro das cotas)

---

## 🔍 Funcionalidades

- 🔎 **Busca** por nome ou número de pedido
- 📊 **Posição Geral** — rank bruto entre todos os 12.833 candidatos com perfil
- 🟢 **Posição Pós-T1** — sua posição descontando os 1.800 já convocados na 1ª chamada
- 🔵 **Simulação de 2ª Chamada (T2)** — informe quantas vagas e veja quem entra, sua nova posição e quantos pontos faltam
- 🟠 **Simulação de 3ª Chamada (T3)** — mesma lógica, partindo de onde a T2 parou
- 🎯 **Nota de Corte** por sub-lista — mostra exatamente a pontuação do último convocado em cada chamada
- ❌ **Filtro de eliminados** — oculta/exibe quem foi eliminado por não bater o mínimo em CB ou CE
- 🚫 **Filtro de ausentes** — oculta/exibe quem faltou na prova
- 📑 Filtros por **segmento** (Ampla / Cotas) e **gênero**

---

## 📁 Dados utilizados

Os dados foram extraídos diretamente do resultado oficial publicado no **Diário Oficial do Estado do Ceará** — edição de 14 de agosto de 2025 (Série 3, Ano XVII, Nº 152).

**50.769 candidatos** processados, classificados e ordenados conforme critérios do edital:
1. Maior pontuação total
2. Maior pontuação nas Específicas (CE)
3. Maior pontuação nas Básicas (CB)
4. Ordem alfabética

---

## ⚠️ Aviso

Esta é uma ferramenta **não oficial**, criada para fins informativos e de apoio aos candidatos. Os dados são públicos e foram extraídos do Diário Oficial. Para informações oficiais, consulte sempre o site da [AESP/PMCE](https://www.aesp.ce.gov.br).

A classificação de gênero é inferida pelo primeiro nome (aproximação — pode haver casos atípicos).

---

## 🛠️ Tecnologia

- HTML + CSS + JavaScript puro (sem frameworks)
- Dados comprimidos com Gzip e carregados direto no browser
- Sem backend, sem banco de dados — tudo roda no navegador do usuário

---

## 👤 Autor

Feito com dedicação para a comunidade de candidatos do concurso PMCE 2025.  
Contribuições e correções são bem-vindas via Issues ou Pull Requests.
