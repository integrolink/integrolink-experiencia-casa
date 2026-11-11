# Demonstração IntegroLink Casa

A aplicação e a maquete formam um projeto estático. Todos os comandos, leituras e avisos são simulados no navegador. O projeto não pede conta e não liga a uma instalação Home Assistant.

## Partilhar o link

https://integrolink-casa-demo.bracedtitan.chatgpt.site/

## Incorporar no site IntegroLink

Num editor que permita adicionar HTML, coloca este bloco na página de demonstração. Mantém uma ligação para abrir a experiência separadamente, especialmente útil em ecrãs táteis.

```html
<iframe
  src="https://integrolink-casa-demo.bracedtitan.chatgpt.site/"
  title="Demonstração interativa IntegroLink Casa"
  style="display:block;width:100%;height: min(900px, calc(100dvh - 80px));min-height:540px;border:0;border-radius:24px"
  allow="fullscreen"
  allowfullscreen
  loading="lazy"
></iframe>
```

Se preferires alojar a demo no mesmo domínio do teu site, publica a pasta `dist` inteira, incluindo `vendor`, numa rota como `/experimentar/`. O ponto de entrada é `dist/index.html`. Os ficheiros JavaScript e as imagens usam caminhos relativos. O servidor deve servir `.js` como JavaScript e `.svg` como SVG.

## Rever e editar no PC

Abre esta pasta no VS Code. `dist/app.js` contém os estados e controlos simulados. `dist/house.js` contém a maquete, a iluminação e as animações. `dist/styles.css` define a apresentação nos diferentes ecrãs. A pasta `vendor` contém o Three.js e a respetiva licença.

Com Python instalado, abre um terminal nesta pasta e corre:

```powershell
py -m http.server 8080 --bind 127.0.0.1 --directory dist
```

Depois abre http://127.0.0.1:8080/. Em iPad e ecrãs táteis, usa o link direto para dar mais espaço à demo.

## Utilizar numa feira

1. Abre a demo e toca em **Começar a explorar**.
2. Num iPad ou computador, vê a app e a maquete lado a lado. Em telemóveis, a casa fica por cima dos controlos e a app desliza abaixo.
3. Mostra uma divisão, o zoom, os estores ou o cenário Cinema. Para o aviso, ativa **Ausente** e liga uma luz apagada diretamente na maquete.
4. Usa **Repor demonstração** entre visitantes. O botão de ecrã inteiro aparece quando o navegador disponibiliza essa função.

## O que a demo representa

- Luzes, estores, portão, climatização, televisão e termoacumulador representam equipamentos com as respetivas integrações compatíveis.
- A rega representa o comando de uma zona de um controlador compatível, por exemplo Rain Bird.
- A produção solar representa leituras de um inversor integrado. O gráfico e a potência são fictícios.
- A vista de câmara é gerada a partir da maquete e a deteção é acionada pelo visitante.
- Os avisos aparecem dentro da app simulada. Numa instalação real, as notificações dependem do dispositivo, da integração e da automatização configurada.

Documentação de referência:

- https://www.home-assistant.io/docs/configuration/entities_domains/
- https://www.home-assistant.io/integrations/rainbird/
- https://www.home-assistant.io/docs/energy/solar-panels/

