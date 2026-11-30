# FinanSmart · Controle de gastos

Tela de visão geral do FinanSmart. O painel reúne saldo, receitas, despesas por categoria, orçamento e movimentações de novembro de 2026. Os dados são fictícios.

## Como abrir

1. No GitHub, clique em **Code → Download ZIP**.
2. Extraia o ZIP inteiro para uma pasta.
3. Abra **index.html** no navegador.

O painel funciona offline, inclusive as fontes, os ícones e a opção **Baixar extrato**. Em **Últimas movimentações**, selecione **Ver todas** para consultar as oito movimentações do mês.

## Tecnologias

HTML semântico e Tailwind CSS 4. As classes responsivas do Tailwind adaptam os cartões, a navegação e a tabela para celular e computador.

O visual foi adaptado do template **Landing Page Aplicativo (Porquinho)** do DevLabz. A página usa as fontes Figtree e Instrument Serif. O cofrinho do cartão de saldo é uma imagem local renderizada a partir do modelo 3D do template.

| Arquivo | Função |
| --- | --- |
| `index.html` | Estrutura e conteúdo da única tela |
| `src/estilos.css` | Tema, componentes e entrada do Tailwind |
| `css/estilos.css` | Folha de estilos compilada que o navegador carrega |
| `assets/` | Marca, ilustração do cofrinho, fontes e licenças |
| `dados/extrato-novembro-2026.csv` | Extrato para download |

## Recompilar o CSS

Somente para editar o projeto, com Node.js 20 ou superior e npm instalados, execute na raiz do repositório.

```sh
npm ci
npm run build:css
```
