# Dicionário de Matemática em Haskell
![Banner do Dicionário de Matemática em Haskell](og-share.png)


Projeto educacional de terminal que organiza fórmulas de álgebra, geometria e estatística em módulos Haskell. Esta pasta é um projeto de programação, não uma aplicação web; a página do GitHub Pages funciona como uma apresentação do código.

![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/math-dictionary-haskell)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/math-dictionary-haskell)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/math-dictionary-haskell)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/math-dictionary-haskell)
![Link Checker](https://github.com/gabrielaraujo-eng/math-dictionary-haskell/actions/workflows/link-checker.yml/badge.svg)
![Deploy Status](https://github.com/gabrielaraujo-eng/math-dictionary-haskell/actions/workflows/pages.yml/badge.svg)

## Estrutura

- `src/Algebra.hs`: Bhaskara, fatorial, Fibonacci e números primos.
- `src/Geometry.hs`: áreas e volumes de figuras geométricas.
- `src/Statistics.hs`: média, variância e desvio padrão.
- `src/Main.hs`: ponto de entrada e exemplos de uso.
- `math-dictionary.cabal`: configuração do pacote Cabal.

## GitHub Pages

O workflow em `.github/workflows/pages.yml` publica a página de apresentação. Para ativar a publicação pela primeira vez, abra **Settings → Pages** no repositório e selecione **GitHub Actions** como fonte.

URL esperada: <https://gabrielaraujo-eng.github.io/math-dictionary-haskell/>

## Créditos

Desenvolvido por Gabriel Lúcio de Araújo como estudo de programação funcional aplicada à matemática.
