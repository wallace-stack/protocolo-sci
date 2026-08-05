# PROTOCOLO.SCI — Landing page com calculadora de IMC

Landing page de página única sobre treino e nutrição baseados em evidência, com calculadora
de IMC que gera recomendações por faixa. Projeto **demonstrativo**: a marca é fictícia e o
conteúdo é educativo, não prescritivo.

**Demo:** [ver online](https://wallace-stack.github.io/protocolo-sci/) · **Autor:** Wallace Araujo — [The W Systems](https://the-w-system.vercel.app/)

![Preview da página](docs/preview.png)

---

## Sobre o projeto

O nicho de fitness é dominado por promessa e achismo. A proposta aqui foi construir uma página
que faz o oposto: mostra faixas de referência usadas na literatura de nutrição esportiva e
fisiologia do exercício, deixa explícito de onde vêm os números e reforça que nada substitui
avaliação profissional.

A calculadora é o centro da página — o visitante entra com peso e altura, recebe a faixa de
IMC e vê recomendações gerais de alimentação e treino correspondentes, com o resultado
anunciado por `aria-live` para leitores de tela. Como o tema toca em peso e déficit calórico,
o aviso de responsabilidade fica visível junto ao formulário, não só no rodapé — não é um
tema neutro para todo mundo.

## Destaques técnicos

- **HTML, CSS e JavaScript puros** — sem framework, sem build, sem dependências de runtime
- **Animações scroll-driven em CSS nativo** (`animation-timeline: view()` e `scroll(root)`),
  com fallback automático via `IntersectionObserver` detectado por `CSS.supports()` — a
  página nunca registra um listener de scroll em navegador que já resolve isso sozinho em CSS
- **Calculadora de IMC** com faixas da OMS, saída dinâmica e conteúdo adaptado por faixa
- **Design system em CSS custom properties**, com cores em HSL derivadas de variáveis de matiz
- **`@property` (CSS Houdini)** para registrar um ângulo animável e desenhar uma borda em
  conic-gradient girando ao redor do card da calculadora — sem isso o navegador não interpola
  o custom property, só troca de valor abruptamente
- **Glassmorphism** com `backdrop-filter`, grid animado de fundo e barra de progresso de leitura
- **Acessibilidade**: navegação por teclado nos cards expansíveis (`Enter` e `Espaço`),
  `aria-live` no resultado, foco visível e respeito total a `prefers-reduced-motion` —
  partículas, scanline e transições são desligadas para quem prefere menos movimento
- **Progressive enhancement**: cada efeito tem caminho de degradação definido, incluindo um
  `<noscript>` que garante conteúdo visível mesmo sem JavaScript

## Estrutura

```
index.html        # página completa — HTML, CSS e JS em arquivo único
docs/preview.png   # screenshot usado no README e como imagem de Open Graph
```

Arquivo único por decisão de projeto: a página é estática, hospedável em qualquer lugar e
carrega sem nenhuma requisição além das fontes.

## Como rodar

Abra o `index.html` no navegador. Nenhuma instalação necessária.

Para servir localmente:

```bash
npx serve .
```

## Decisões de projeto

| Decisão | Motivo |
|---|---|
| Sem framework | Página estática sem rotas nem estado compartilhado; React seria peso sem retorno |
| Scroll-driven animations em CSS | Roda na thread de composição, sem custo de JS a cada scroll |
| Fallback em JS apenas quando necessário | `CSS.supports()` evita registrar listeners em navegadores que já resolvem em CSS |
| Faixas em vez de números exatos | O conteúdo é educativo; prescrição individual exige profissional |
| Disclaimer perto do formulário, não só no rodapé | Peso e déficit calórico podem ser gatilho sensível; o aviso precisa estar onde a decisão é tomada |

## Aviso

Conteúdo educativo, baseado em literatura geral de nutrição esportiva e fisiologia do
exercício. A calculadora usa a fórmula de IMC da OMS e serve apenas como triagem inicial.
Nada aqui substitui avaliação de médico, nutricionista ou educador físico.

## Stack

HTML5 · CSS3 (custom properties, scroll-driven animations, `@property`) · JavaScript (vanilla) · Google Fonts

## Licença

MIT — livre para usar como referência.

---

Feito por **Wallace Araujo** · [The W Systems](https://the-w-system.vercel.app/)
Desenvolvedor full-stack — Node.js, NestJS, TypeScript, React, Next.js, PostgreSQL
