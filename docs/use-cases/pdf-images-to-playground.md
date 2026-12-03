---
title: "Imagens em PDF para o Playground"
description: "Produtos cuja imagem é um PDF — uma ficha técnica, uma página de catálogo — continuam mostrando-a numa demonstração no Playground ou numa hospedagem sem Ghostscript."
translatedFrom: "3cb3c01541497e871a4c7231293f9a4841cceea1"
---

## O cenário

A loja vende peças, e alguns produtos usam a ficha técnica em PDF como imagem do produto: no seletor, **Todos os itens de mídia** deixa escolher um PDF. O servidor tem Imagick com Ghostscript, então o WordPress fez uma pré-visualização da primeira página de cada PDF (`spec-sheet-pdf.jpg` e os tamanhos dela), e a loja a mostra. Os produtos vão para uma demonstração no WordPress Playground para um cliente.

O WordPress Playground — como muitas hospedagens — não tem Ghostscript. O importador refaz os tamanhos de cada anexo, não consegue refazer a pré-visualização de um PDF, e os produtos chegariam sem imagem.

## Os passos

1. Na loja, **Ferramentas → Exportar**: marque **Produtos** (ou os da demonstração), com **Arquivos de mídia** ativado.
2. Escolha o formato **Playground**, exporte e abra o .zip no Playground (ou importe um pacote no outro site).

## O que o arquivo leva

- O próprio PDF e a pré-visualização que o WordPress fez dele: `spec-sheet-pdf.jpg` e cada um dos tamanhos dela, ao lado do PDF em `uploads/`.
- Na importação, quando o site não conseguiu fazer a pré-visualização, a do pacote volta no lugar dela (também no Playground, onde o Eizport não está instalado), e o anexo ganha os tamanhos: o produto mostra a mesma imagem da loja.

## O que não leva

- Um PDF sem pré-visualização na loja (feito sem Ghostscript) não tem nenhuma para levar: continua um arquivo sem imagem, como estava.
- Um site que consegue fazer pré-visualizações faz as dele; as do pacote não são usadas.
