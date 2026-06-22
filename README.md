# Porsche Sales Dashboard

Dashboard interativo de análise de vendas, construído com HTML, CSS e Chart.js, com dados fictícios de vendas de veículos Porsche.

## 📚 Contexto

Dashboard feito durante o curso **DIO — Aceleração: AI Reports com Excel, GPT Agents e Claude Code**.

**IA utilizada:** Claude (Anthropic)

## 🛠️ Como foi feito

1. Sanitização dos dados de vendas (planilha original) em Python, com tratamento de inconsistências (datas inválidas, quilometragem em formatos variados, nomes de clientes mal formatados).
2. Conversão da planilha sanitizada para CSV.
3. Construção do dashboard em HTML/CSS/JavaScript, com:
   - Filtros dinâmicos (Modelo, Ano do Modelo, Cidade, Forma de Pagamento)
   - KPIs principais (total de vendas, modelo mais popular, receita total estimada)
   - Gráficos interativos com Chart.js (modelos, anos, cidades, formas de pagamento)
   - Painel de destaque ("Spotlight") com estatísticas do modelo selecionado
4. Identidade visual inspirada na Porsche Brasil (fundo claro, tipografia Manrope, vermelho como cor de destaque).
5. Iteração de design e funcionalidades em conversa com a IA Claude, testando e refinando o resultado.

## 🚀 Como usar

Basta abrir o arquivo `index.html` em qualquer navegador. Não há dependências de backend — os dados estão embutidos no próprio arquivo.

## 📁 Estrutura

```
.
├── index.html      # Dashboard completo (HTML + CSS + JS)
└── README.md       # Este arquivo
```

## 🧑‍💻 Autor

Pablo — Curso DIO: AI Reports com Excel, GPT Agents e Claude Code
