# Passeio pelo campus da UFJF

O campus da Universidade Federal de Juiz de Fora em 3D, em escala real, para andar e voar. É uma maquete independente, sem vínculo com a universidade.

**[Abrir no navegador](https://rodericko1990.github.io/passeio-ufjf/)** · **[Baixar para Mac](../../releases/latest/download/Passeio_UFJF_Mac.zip)** · **[Baixar para Windows](../../releases/latest/download/Passeio_UFJF_Windows.zip)**

![Praça Cívica, Reitoria e Centro de Ciências vistos do alto](imagens/praca-civica.jpg)

| | |
|---|---|
| ![Centro de Ciências](imagens/centro-de-ciencias.jpg) Centro de Ciências | ![Jardim da Reitoria](imagens/jardim-da-reitoria.jpg) Jardim da Reitoria |
| ![Lago dos Manacás](imagens/lago-dos-manacas.jpg) Lago dos Manacás | ![Pórtico Norte](imagens/portico-norte.jpg) Pórtico Norte |
| ![ICH](imagens/ich.jpg) ICH | ![Pista da FAEFID](imagens/pista-da-faefid.jpg) Pista da FAEFID |

As imagens são do programa para computador.

## Qual versão usar

| | Navegador | Mac e Windows |
|---|---|---|
| **Precisa de** | navegador atual com WebGL 2 | Mac com chip Apple e macOS 12 ou mais novo, ou Windows 10 ou 11 de 64 bits |
| **Baixa** | 32 a 44 MB, ao abrir a página | cerca de 0,9 GB, uma vez |
| **Imagem** | mais leve, com controles de toque para celular | mais árvores, reflexos e detalhes |

## Como abrir o programa

**Mac.** Extraia o zip e dê dois cliques em `Passeio UFJF`. O programa não é registrado na Apple, então o Mac recusa a primeira abertura. Depois da recusa, vá em Ajustes do Sistema > Privacidade e Segurança e clique em Abrir Mesmo Assim.

**Windows.** Extraia tudo e abra `Passeio UFJF.exe`. O programa não tem assinatura paga, então pode aparecer um aviso azul. Clique em Mais informações e em Executar assim mesmo.

## Comandos

| Tecla | O que faz |
|---|---|
| W A S D ou setas | anda |
| mouse | olha em volta (no navegador, arraste) |
| Shift | vai mais rápido |
| Espaço | pula |
| F | levanta voo ou pousa |
| E e Q | sobe e desce, voando |
| M ou Esc | mapa, lugares e ajustes (no navegador, botão Lugares) |

## O que é real e o que é aproximado

- **Do mapa:** posição e contorno dos prédios, ruas, calçadas, escadas, lago e praça. Faltavam 26 prédios, que foram traçados sobre imagem de satélite.
- **Do relevo publicado:** morros, platôs e encostas.
- **Aproximado:** fachadas, cores, portas e janelas, feitas a partir de fotos, e a altura de parte dos prédios.
- **Inventado:** as salas atrás dos vidros, a espécie de cada árvore, os carros e o desenho das casas do bairro.
- **De fora, de propósito:** murais, marcas e letreiros.

## Créditos e licenças

Todos os dados abaixo foram adaptados para a maquete. **O relevo do campus não permite uso comercial, e por isso este projeto também não.**

| O quê | De quem | Licença |
|---|---|---|
| Ruas, prédios e áreas verdes | © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright) | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Relevo do campus | Vicente dos Santos Guilherme Júnior e Inácio Andruski Guimarães, [Instrumentos de planejamento urbano em campi universitários](https://revistas.ufrj.br/index.php/pgpu/article/view/58004), *Práticas em Gestão Pública Universitária*, v. 7, n. 2, 2023 | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br) |
| Alturas do entorno | [Google Open Buildings 2.5D Temporal](https://sites.research.google/gr/open-buildings/temporal) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br) |
| Relevo da cidade | [Terrain Tiles](https://registry.opendata.aws/terrain-tiles), da Mapzen, com dados do SRTM cedidos pelo U.S. Geological Survey | [termos de atribuição](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) |
| Leitura e redução das malhas | [meshoptimizer](https://github.com/zeux/meshoptimizer), de Arseny Kapoulkine | [MIT](licencas/meshoptimizer-MIT.txt) |
| Letra Barlow | [The Barlow Project Authors](https://github.com/jpt/barlow) | [OFL 1.1](licencas/Barlow-OFL.txt) |

O recorte do OpenStreetMap usado aqui e os 26 prédios acrescentados estão na pasta [`mapa`](mapa), em GeoJSON, também sob a ODbL.

As texturas e o céu foram gerados para este projeto. O programa para computador foi feito com Unity.
