# FintechPay – Painel inicial

Atividade individual da **Fase 4 – FIAP (Análise e Desenvolvimento de Sistemas)**:
"Muito estilo sem sofrimento e Rede Social dos Desenvolvedores".

Recriação de **uma tela** do projeto FintechPay (Fase 2) com **HTML, CSS e Tailwind CSS**:
o **painel inicial** da conta, com saldo, resumo de entradas e saídas, ações rápidas,
últimas movimentações e cartão.

## Como abrir

1. Baixe ou clone este repositório.
2. Dê dois cliques no arquivo `index.html`.

Não é preciso instalar nada nem ter internet: o CSS do Tailwind já está gerado em `css/style.css`.

## Estrutura

```
fintechpay/
├── index.html      → estrutura da tela (HTML + classes do Tailwind)
├── css/
│   └── style.css   → CSS final gerado pelo Tailwind (é o arquivo que a página carrega)
├── src/
│   └── input.css   → identidade visual (cores, fonte, componentes) usada para gerar o style.css
└── README.md
```

## Tecnologias

- HTML5 semântico
- Tailwind CSS v4 (compilado para um arquivo local)
- Responsivo (celular, tablet e computador)
- Sem JavaScript: o botão de ocultar o saldo funciona apenas com CSS

## Gerar o CSS novamente (opcional)

Somente se alterar classes no HTML ou o `src/input.css` (requer Node.js):

```
npx @tailwindcss/cli -i ./src/input.css -o ./css/style.css
```

Autor: Guilherme de Souza e Gomes
