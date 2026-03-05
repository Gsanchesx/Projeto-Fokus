# 🕒 Projeto Focus - Timer de Produtividade

Este projeto é uma aplicação de gerenciamento de tempo baseada na técnica Pomodoro, desenvolvida durante a formação de JavaScript da **Alura**. O foco principal foi a criação de uma interface dinâmica e funcional utilizando manipulação de DOM.

# 🚀 Funcionalidades
- **Modos de Tempo**: Alternância entre Foco (25 min), Descanso Curto (5 min) e Descanso Longo (15 min).
- **Interface Dinâmica**: Alteração de imagens, cores de fundo e textos conforme o contexto selecionado.
- **Feedback Sonoro**: Sons para início, pausa, finalização do tempo e opção de música de fundo relaxante.
- **Cronômetro**: Contagem regressiva precisa com atualização em tempo real na tela.

# 🧠 Conceitos de JavaScript Aplicados
Para construir este projeto, utilizei diversos métodos fundamentais do JavaScript para interagir com o navegador (DOM):

* **Manipulação de Elementos**: Seleção e controle de elementos HTML via `querySelector` e `querySelectorAll`.
* **Gestão de Classes e Atributos**: Uso de `classList.toggle/add/remove` para estados visuais e `setAttribute` para trocar imagens e temas.
* **Eventos**: Implementação de `addEventListener` para capturar cliques nos botões e mudanças no interruptor de música.
* **Temporizadores**: Utilização de `setInterval` e `clearInterval` para gerenciar o fluxo da contagem regressiva.
* **Áudio Dinâmico**: Controle de reprodução e pausa de arquivos de áudio através da API `Audio()`.
* **Formatação de Dados**: Uso do objeto `Date` para transformar segundos brutos no formato visual `MM:SS`.

# 🛠️ Tecnologias
- HTML5
- CSS3
- JavaScript
