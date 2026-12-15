# Muse Gadget na CYD ST7789 (ESP32-2432S028 de duas USB)

Firmware do [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)
adaptado para a variante da Cheap Yellow Display com **duas portas USB**
(micro-USB + USB-C) e display **ST7789** 240×320 com touch (etiqueta da
caixa: "带触摸7789"). O suporte oficial da CYD cobre só a variante de uma
USB com ILI9341; nesta, sem a adaptação, a placa até conecta no Wi-Fi, mas
a sessão com o Muse não sobe ("session buffer alloc failed") por falta de
RAM.

Testado em hardware real (dez/2026): conecta, mostra o avatar e o nome,
recebe imagens e toca avisos sonoros no alto-falante da placa.

## Como fica

Conectado, com o avatar dançando e o pontinho verde:

![CYD conectada, avatar do Muse na tela](fotos/cyd-funcionando.jpg)

Recebendo uma imagem (uma notícia enviada pelo Muse):

![CYD mostrando uma notícia](fotos/20261215_014432.jpg)

## O que a adaptação faz

- Novo backend de display ST7789 para a CYD (mesmos pinos SPI da variante
  ILI9341, sem espelhamento, ordem de cor RGB, inversão desligada).
- Perfil de sessão econômico (buffers pequenos, decodificação no próprio
  buffer, buffers reservados no boot) para caber nos ~320 KB de RAM sem
  PSRAM.
- Margens de download de imagem reduzidas para o tamanho da sessão, para
  `display.draw_file`/`draw_url` funcionarem.
- Avisos sonoros no alto-falante (GPIO26 → amplificador da placa): dois
  tons ao conectar, três tons quando uma imagem chega, dois tons graves
  em erro.

Limitações: é um gadget de **status** — animação, nome, imagens e bips.
Sem microfone, sem voz, touch não usado, sem OTA. A animação é um loop;
ela não muda de expressão quando o Muse está trabalhando.

## Download

- Primeira instalação: [`Firmware completo, primeira instalação.bin`](Firmware%20completo%2C%20primeira%20instala%C3%A7%C3%A3o.bin)
- Atualização: [`Firmware v8, atualização.bin`](Firmware%20v8%2C%20atualiza%C3%A7%C3%A3o.bin)

## Como gravar

Você precisa de: a placa, um cabo USB **de dados** (cabo só de carga não
funciona) e Chrome ou Edge no computador.

> Confira a sua placa antes: este firmware é só para a CYD de **duas USB**
> com display **ST7789**. Se a sua tem uma USB só (ILI9341), use o suporte
> oficial do SDK, não este arquivo.

1. Abra o [Adafruit WebSerial ESPTool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/).
2. Clique em **Connect** e escolha a porta da placa (aparece como CH340).
3. **Primeira instalação:** clique em **Erase** e espere terminar. Depois
   selecione `Firmware completo, primeira instalação.bin`, confira o
   campo de offset em **0** e clique em **Program**. Espere chegar a 100%
   antes de mexer no cabo (leva cerca de um minuto e meio).
   **Atualização** (já tem o firmware e quer manter token/Wi-Fi): **não**
   clique em Erase. Selecione `Firmware v8, atualização.bin`, digite
   **20000** no campo de offset (a ferramenta mostra `0x20000`) e clique
   em **Program**. Apagar nessa etapa apaga o token e o Wi-Fi salvos.
4. Aperte **RST** na placa. O avatar do Muse aparece com barrinhas azuis.
5. **Feche a aba do ESPTool** antes de configurar: ela segura a porta USB
   e o site de instalação não consegue falar com a placa com ela aberta.

## Configurar

1. Gere um token em https://gadgets.muse.ai/settings/sdk-tokens
   (não compartilhe esse token com ninguém).
2. Em https://gadgets.muse.ai/install, cole o token no cartão
   **"Send your token to a gadget"** e escolha a porta da placa.
   Ela reinicia configurada. (A lista de placas da página não tem a CYD;
   ignore.)
3. Com o Bluetooth do celular ligado e a placa perto, no app do Muse:
   **Configurações → Dispositivos → Modo desenvolvedor**
   → ative *Allow community devices* → **Adicionar dispositivo** →
   `MuseGadget-Disp-XXXXXX`, confirme o código, aperte **BOOT** quando
   pedir e informe um Wi-Fi **2,4 GHz** (rede 5 GHz não funciona; nome e
   senha sem acento evitam problema). Para trocar de Wi-Fi depois, repita
   só este passo; não precisa gravar de novo nem reenviar o token.
4. Conectado: pontinho verde no canto da tela e dois tons no alto-falante.

Problemas comuns:

- **Barrinhas azuis piscando sem parar:** a sessão não subiu. Segure
  **BOOT por 5 s** com a placa ligada para resetar pareamento/Wi-Fi
  (não apaga firmware nem token) e refaça o passo 3 perto do roteador.
- **Nome espelhado ou cores trocadas:** você gravou uma versão antiga;
  atualize com o bin mais recente no offset 20000, sem apagar.
- **Sem som:** confira o alto-falante no conector da placa; o volume é
  propositalmente moderado.

## Compilar do código

`cyd-st7789.patch` traz as mudanças sobre o commit `71aef5aa` do SDK
oficial. Aplique com `git apply cyd-st7789.patch` e compile:

```bash
cd esp32
tools/board.sh esp32-2432s028-st7789 build
```

Nenhum token vai embutido no firmware; cada pessoa envia o seu pelo site,
como no passo de configuração.

## Créditos

Adaptação feita e testada com o Lucas, dono da placa, em dezembro de 2026,
para ninguém mais quebrar a cabeça com essa variante. Firmware base:
Meta, muse-gadget-sdk (licença do repositório oficial).
