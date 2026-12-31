# XWT Linux

Linux com interface gráfica para Xbox 360.

O XWT Linux é uma distribuição própria para Xbox 360 — não é uma cópia de Ubuntu ou Debian. É montada com Buildroot + kernel Linux 7.2.15-xenon (base Free60 Xenon) e uma camada de usuário feita sob medida para o console. O kernel é PPC64 big-endian, com páginas de 64K, SMP e suporte ao Xenon; o pacote do Xbox usa o wrapper ELF32 `zImage.xenon` porque o XeLL só carrega ELF32.

**Criador e mantenedor:** DVDBRN

## Características

- Roda somente a partir de um pendrive FAT32 com MBR, sem gravar NAND, KV, SMC ou firmware — em consoles com RGH/JTAG e XeLL
- Duas etapas: um initrd pequeno de até 32 MiB (stage 1) e pacotes SquashFS em `xwt/packs/` (stage 2), com atualizações modulares `.xwpkg`
- Boot pelo `default.xex` (XellLaunch2) → XeLL → `kboot.conf` → `vmlinux`; o sistema monta o pendrive, carrega os packs e sobe o desktop SDL renderizado direto no framebuffer do Xenos (sem X11)
- Menu de texto como reserva quando não existe framebuffer compatível
- Ponte de controle Xbox (`xpad`/`joydev` → `uinput`), armazenamento USB, rede
- Navegador NetSurf, Doom, ferramentas de diagnóstico e log de boot
- Wi-Fi: módulo interno do Xbox 360 Slim (88W8786U via `mwifiex_usb`) e adaptadores USB Ralink, MediaTek e Realtek, com `wpa_supplicant`, `iw` e os utilitários `xwt-wifi`
- A árvore de módulos do console e a do QEMU ficam separadas no initrd, e o sistema escolhe a certa conforme a plataforma
- Alvos QEMU (powernv e pseries) para testar o sistema sem o console, inclusive com rádio Wi-Fi simulado `mac80211_hwsim`

## Instalação

1. Formate um pendrive em FAT32 (MBR, não GPT/exFAT).
2. Extraia o conteúdo do pacote na raiz do pendrive, mantendo as pastas.
3. Inicie `default.xex` pelo Aurora/XeXMenu — o boot é automático (timeout=0 no kboot.conf).

O pacote mais recente está na seção [Releases](../../releases) (`XWT-Linux-v1-beta.zip`). Detalhes completos em `xwt/README-INSTALL-PT-BR.txt` dentro do pacote.

## Conteúdo do repositório

- `XWT-Linux-source.zip` — código-fonte do projeto
- `usb/XWT-Linux-v1-beta.zip` — pacote USB pronto para o console (v1 beta)

## Verificação

Antes de levar ao console, confira a estrutura do pendrive no PC:

```bash
python3 xwt/tools/xwt-preflight.py <pendrive>
```

## Autoria e licenças

O XWT Linux como distribuição, empacotamento, scripts, desktop, utilitários e integração para Xbox 360 é projeto de DVDBRN. Ele usa componentes de código aberto de terceiros — kernel Linux criado por Linus Torvalds e mantido pela comunidade, patches do projeto Free60/Xenon, Buildroot, glibc, BusyBox, SDL, NetSurf, wpa_supplicant, entre outros — cada um com sua licença e seus autores originais (ver `xwt/THIRD-PARTY-NOTICES.txt` no pacote).

Este projeto não é afiliado à Microsoft nem ao Free60.