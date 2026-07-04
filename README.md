# Fix do delay do Caps Lock no Linux (Wayland / COSMIC) com keyd

Correção do **atraso ao desligar o Caps Lock** em desktops Wayland modernos
(testado no **Pop!_OS 24.04 + COSMIC**), mantendo **maiúsculas funcionando** e o
**LED físico do teclado**.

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
- A opção `layer_indicator = 1` acende o **LED físico do Caps Lock** enquanto a
  camada está ativa, recuperando o indicador visual.

## Passo a passo

### 1. Dependências de compilação

```bash
sudo apt-get update
sudo apt-get install -y git make gcc
```

### 2. Clonar e compilar o keyd

```bash
git clone https://github.com/rvaiya/keyd ~/keyd-build
cd ~/keyd-build
make
```

### 3. Instalar

```bash
sudo make install
```

### 4. Criar a configuração

Crie `/etc/keyd/default.conf` com o conteúdo do arquivo [`default.conf`](./default.conf)
deste repositório:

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

### 5. Habilitar o serviço (sobe no boot)

```bash
sudo systemctl enable --now keyd
```

### 6. Testar

- Aperte Caps Lock → LED acende; digite → sai MAIÚSCULA.
- Aperte de novo → LED apaga; desligar é **instantâneo**.

Para inspecionar eventos em tempo real: `sudo keyd monitor`.
Após editar a config: `sudo keyd reload`.

## Como funciona

| Item | Mecanismo |
|------|-----------|
| Sem delay | `toggle(caps)` + `[caps:S]` seguram Shift em vez do modificador Lock |
| Maiúsculas | a camada `caps` aplica Shift enquanto ativa |
| LED físico | `layer_indicator = 1` acende a luz do Caps quando a camada está ativa |
| Boot | serviço systemd `keyd` (`enable --now`) |

## Notas e limitações

- Como o "Caps Lock" agora é baseado em **Shift**, enquanto ligado a **fileira de
  números vira símbolos** (`1`→`!`, etc.). O Caps Lock tradicional só afeta letras.
  Para a maioria (siglas/palavras em maiúscula) isso é irrelevante.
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

## Créditos

- [keyd](https://github.com/rvaiya/keyd) — Raheman Vaiya
