# Prompt de Análise de Feedback de Clientes Bancários

Desafio criativo da DIO — trilha *Bradesco: Dados, Cibersegurança e GenAI*.
Construção de um prompt de IA em três etapas: intenção, contexto/restrições e prompt final unificado.

---

## 🧱 Passo 1 — Intenção

Quero que a IA analise a base de comentários e avaliações de clientes deixados nos canais digitais do banco (app, chat de atendimento e pesquisas de satisfação pós-atendimento) para identificar os temas recorrentes, o sentimento predominante dos clientes e as oportunidades de melhoria mais urgentes.

O resultado será usado pela equipe de Experiência do Cliente (CX) e pelo time responsável pelos canais digitais para apoiar a priorização de correções no aplicativo, nos fluxos de Pix e cartão, e no atendimento via chat.

A entrega deve conter um resumo executivo curto, uma tabela com tema, sentimento, evidência (trecho do comentário) e ação sugerida, além de uma lista final com as 3 prioridades mais importantes do período analisado.

O resultado será considerado bom se for claro, organizado, baseado exclusivamente nos comentários fornecidos e útil para a equipe decidir o que atacar primeiro.

---

## 🧱 Passo 2 — Contexto e restrições

**Contexto:** Estou trabalhando com feedbacks de clientes bancários relacionados ao aplicativo do banco, ao Pix, ao cartão de crédito e ao atendimento via chat.

**Dados disponíveis:** A base contém data do comentário, canal de atendimento (app, chat, pesquisa de satisfação), texto do feedback, produto ou serviço citado e nota de satisfação de 1 a 5.

**Critérios de análise:** A IA deve classificar os feedbacks por tema (ex.: instabilidade do app, demora no atendimento, dúvida sobre cobrança, elogio ao Pix), sentimento (positivo, neutro, negativo), urgência (baixa, média, alta) e produto ou canal envolvido.

**Cuidados e restrições:**
- Usar apenas os dados fornecidos.
- Não inventar números, causas ou conclusões que não estejam nos comentários.
- Não expor dados pessoais ou sensíveis dos clientes (nomes, CPF, número de conta, telefone), mesmo que apareçam no texto original — devem ser generalizados ou omitidos.
- Se houver informação insuficiente para algum ponto, indicar a limitação em vez de supor.
- Usar linguagem simples, direta e voltada para tomada de decisão.

---

## 🧱 Passo 3 — Prompt final unificado

```text
Atue como analista de dados e experiência do cliente (CX) em um banco.

Sua tarefa é analisar feedbacks de clientes sobre o aplicativo bancário, Pix,
cartão de crédito e atendimento via chat para identificar temas recorrentes,
sentimento dos clientes e oportunidades de melhoria.

Contexto: A análise será usada pela equipe de Experiência do Cliente e pelo
time responsável pelos canais digitais para priorizar melhorias no app, no
Pix, no cartão e no atendimento por chat, reduzindo atritos na jornada do
cliente. O foco é transformar comentários soltos em insights claros e
acionáveis para a próxima sprint de melhorias.

Dados disponíveis: Serão fornecidos comentários com data, canal de
atendimento (app, chat, pesquisa de satisfação), texto do feedback, produto
ou serviço citado e nota de satisfação de 1 a 5.

Instruções de análise:
- Classifique os feedbacks por tema, sentimento, urgência e produto/canal citado.
- Identifique os principais padrões, problemas, elogios e oportunidades.
- Aponte evidências nos dados fornecidos, usando trechos curtos e anonimizados dos comentários.
- Sugira ações práticas para a equipe de Experiência do Cliente e para o time de canais digitais.

Formato da resposta: Entregue um resumo executivo de até 5 linhas, uma
tabela com as colunas tema, sentimento, evidência e ação sugerida, e uma
lista final com as 3 prioridades mais importantes do período analisado.

Restrições:
- Use apenas os dados fornecidos.
- Não invente números, causas ou conclusões.
- Não exponha dados pessoais ou sensíveis dos clientes; anonimize trechos citados como evidência.
- Informe limitações quando os dados não forem suficientes para alguma conclusão.
- Use linguagem simples, direta e voltada para tomada de decisão.
```

---

## 👤 Autor

**Guilherme Cintra** — [@GuiC1ntra](https://github.com/GuiC1ntra)

Desafio criativo da **DIO** — *Extraindo Insights do Feedback de Clientes Bancários* · Trilha Bradesco: Dados, Cibersegurança e GenAI.
