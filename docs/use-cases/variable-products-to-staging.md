---
title: "Produtos variáveis para o staging"
description: "Os produtos variáveis de uma loja levados com os atributos globais — Cor, Tamanho — para que toda variação possa ser escolhida e comprada no outro site."
translatedFrom: "891aca051cc4ad5b1116f4f2dbc05a2b9c0d79bf"
---

## O cenário

A loja local vende uma camiseta como produto variável: os atributos globais **Cor** (Vermelho, Azul) e **Tamanho** (P, G), configurados em **Produtos → Atributos**, formam quatro variações, cada uma com preço, SKU e estoque próprios. O WooCommerce guarda esses atributos numa tabela própria, não em posts nem em termos, então um WXR sozinho não os leva: num site sem eles, o importador descarta os termos deles e o produto chega sem opções para escolher — as variações estão lá, mas ninguém consegue comprá-las.

## Os passos

1. No site local, **Ferramentas → Exportar**: marque **Produtos** (todos, ou só a camiseta: as variações vão junto).
2. **Exportar**, e no staging importe o arquivo (**Ferramentas → Importar → WordPress**, a tela Cópias, um agente pela habilidade `eizport/import` ou `wp eizport import`).

## O que o arquivo leva

- O produto e todas as variações, com preços, SKUs, estoque e imagens.
- Os termos de cada atributo global que os produtos usam (*Vermelho*, *Azul*, *P*, *G*), com a definição de cada atributo: o nome (*Cor*), o tipo, a ordem de classificação padrão e se tem arquivos.

No staging, os atributos que o site não tem são criados antes de os termos e os produtos serem importados, qualquer que seja o jeito de importar — também num .zip do Playground, onde o Eizport não está instalado. A página do produto volta a oferecer as opções, e cada combinação adiciona a sua variação ao carrinho.

## O que não leva

- Um atributo que o staging já tem (mesmo slug, *pa_cor*) é usado como está: o nome e as configurações dele não são sobrescritos.
- Um WXR simples, feito por outro exportador, só nomeia os atributos pelo slug: eles são criados com o slug como nome (*cor*), para renomear em **Produtos → Atributos**.
