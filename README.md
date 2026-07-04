# Fix do delay do Caps Lock no Linux (Wayland / COSMIC) com keyd

Correção do **atraso ao desligar o Caps Lock** em desktops Wayland modernos
(testado no **Pop!_OS 24.04 + COSMIC**), mantendo **maiúsculas funcionando** e o
**LED físico do teclado** — sem piscar no Shift.

## O problema

Em muitas distros Linux existe um atraso perceptível ao **desligar** o Caps Lock:
você aperta a tecla e leva uma fração de segundo até voltar a digitar em minúsculas.

A causa está em como o compositor processa o **modificador Lock** do teclado. Os
fixes antigos (`xkbcomp $DISPLAY ...`, `setxkbmap`, patches no
`/usr/share/X11/xkb/symbols/pc`) eram feitos para **X11** e **não funcionam no
Wayland nativo** — o compositor (cosmic-comp, mutter, etc.) não é um X server.

## A solução

[`keyd`](https://github.com/rvaiya/keyd) atua no nível do **evdev/kernel**, abaixo
do compositor, então funciona igual em X11 e Wayland. A ideia:

- Em vez de emitir o `Caps_Lock` real (que aciona o modificador Lock lento), o keyd
  faz o Caps **alternar uma camada que segura Shift**. O compositor vê apenas Shift,
  nunca um Lock — então **desligar é instantâneo**.
- O **LED físico** é aceso pela opção `layer_indicator` do keyd, mas ela por padrão
  acende para **qualquer** camada (inclusive Shift), fazendo o LED piscar ao usar
  Shift. Este repositório inclui um **patch** de uma linha que faz o
  `layer_indicator` reagir **somente à camada `caps`**.

## Passo a passo

### 1. Dependências de compilação

```bash
sudo apt-get update
sudo apt-get install -y git make gcc
```

### 2. Clonar o keyd

```bash
git clone https://github.com/rvaiya/keyd ~/keyd-build
cd ~/keyd-build
```

### 3. Aplicar o patch do LED (LED só na camada `caps`)

Copie [`led-caps-only.patch`](./led-caps-only.patch) deste repositório para dentro
de `~/keyd-build` e aplique:

```bash
git apply led-caps-only.patch
```

> Sem este patch, o Caps Lock ainda funciona sem delay, mas o LED pisca ao
> pressionar Shift/Ctrl/etc.

### 4. Compilar e instalar

```bash
make
sudo make install
```

### 5. Configuração

Crie `/etc/keyd/default.conf` com o conteúdo de [`default.conf`](./default.conf):

```bash
sudo tee /etc/keyd/default.conf > /dev/null <<'EOF'
[ids]
*

[global]
layer_indicator = 1

[main]
capslock = toggle(caps)

[caps:S]
EOF
```

### 6. Habilitar no boot

```bash
sudo systemctl enable --now keyd
```

`keyd` é um serviço de sistema: sobe automaticamente no boot, antes de qualquer
login. Verifique com `systemctl is-enabled keyd` (deve dizer `enabled`).

### 7. Testar

- Caps Lock → **LED acende**, digite → sai MAIÚSCULA; aperte de novo → **LED apaga**,
  desligar é **instantâneo**.
- Shift → o LED **não** reage (graças ao patch).

Inspecionar em tempo real: `sudo keyd monitor` (teclas) ou `sudo keyd listen`
(camadas). Após editar a config: `sudo keyd reload`.

## Como funciona

| Item | Mecanismo |
|------|-----------|
| Sem delay | `toggle(caps)` + `[caps:S]` seguram Shift em vez do modificador Lock |
| Maiúsculas | a camada `caps` aplica Shift enquanto ativa |
| LED físico | `layer_indicator = 1` + patch que restringe o indicador à camada `caps` |
| Boot | serviço systemd `keyd` (`enable --now`) |

## Notas e limitações

- Como o "Caps Lock" agora é baseado em **Shift**, enquanto ligado a **fileira de
  números vira símbolos** (`1`→`!`, etc.). O Caps Lock tradicional só afeta letras.
- O patch é uma modificação **local** do código do keyd (fixado na camada `caps`).
  **Atualizações futuras do keyd revertem o patch** — basta reaplicar (`git apply`)
  e recompilar. O `keyd --version` de um build patchado aparece como `...-dirty`.
- `layer_indicator` pode ser instável em **alguns** compositores Wayland que
  gerenciam o LED agressivamente. No COSMIC (Pop!_OS 24.04) funcionou.

## Reverter

```bash
sudo tee /etc/keyd/default.conf > /dev/null <<'EOF'
[ids]
*

[main]
capslock = capslock
EOF
sudo keyd reload
```

Ou remover o keyd por completo:

```bash
sudo systemctl disable --now keyd
cd ~/keyd-build && sudo make uninstall
```

## Arquivos deste repositório

- [`default.conf`](./default.conf) — configuração do keyd (`/etc/keyd/default.conf`)
- [`led-caps-only.patch`](./led-caps-only.patch) — patch que restringe o LED à camada `caps`

## Créditos

- [keyd](https://github.com/rvaiya/keyd) — Raheman Vaiya
