# tbxserver — Armbian para TV Boxes (Amlogic S905X & IK316)

Guia completo, imagens prontas e documentação técnica para transformar TV Boxes **Amlogic S905X** e **IK316 (Allwinner H616/H313)** em servidores Linux com **Armbian** e **Wi-Fi funcional**.

> **Download das imagens:** todas as imagens prontas (com Wi-Fi já compilado) e as imagens base originais estão disponíveis para download na aba **[Releases](https://github.com/augustomotta/tbxserver/releases)** deste repositório.

---

## 1. Resumo das Imagens Disponíveis (Releases)

| Modelo | Arquivo na Release | Tamanho | SHA-256 | Login Padrão | Wi-Fi Pré-instalado | Boot / Armazenamento |
|---|---|---|---|---|---|---|
| **Amlogic S905X** | `tbxserver-s905x-armbian-26.11.9-6.12.120-wifi8189es.img.xz` | `606 MB` (`3,04 GiB` descomp.) | `305595b09d1b21d960e91982b1aaaa1b2cfe284d6c71717ed01665e4a098b5c5` | `root` / `1234` | Realtek **RTL8189ES** (`8189es.ko`) | Pendrive USB / SD + instalável na **eMMC** |
| **IK316 (Allwinner H616/H313)** | `ik316-armbian-6.16.1-wifi-ssv6x5x.img.xz` | `246 MB` (`2 GiB` descomp.) | `cf35c3429f2f9718ce15e0891ca452fb395eeab931874a354793ae4002490f5c` | `root` / `1234` | iComm **SSV6006C0 / SSV6X5X** (`ssv6x5x.ko`) | Cartão **microSD** (ou `/boot` no microSD + `/` no USB) |

> **Padrão das duas imagens:** ambas possuem hostname **`tbxserver`**, usuário único **`root`** com senha **`1234`** (SSH liberado) e drivers Wi-Fi já instalados. As imagens base originais sem modificações também podem ser encontradas na aba **Releases** para quem quiser reproduzir o processo do zero.

> **Segurança:** altere a senha padrão (`1234`) logo após o primeiro acesso com o comando `passwd`.

---

## 2. Como Gravar a Imagem (Pendrive ou Cartão microSD)

1. Baixe o arquivo `.img.xz` do seu modelo na aba **[Releases](https://github.com/augustomotta/tbxserver/releases)**.
2. *(Opcional)* Confira a integridade com `sha256sum -c <arquivo>.sha256`.
3. Grave em um pendrive ou cartão microSD (`4 GB+` para S905X, `2 GB+` para IK316):
   - **Interface gráfica:** Balena Etcher, Rufus ou Raspberry Pi Imager (todos aceitam `.img.xz` diretamente).
   - **Linux via terminal:**
     ```bash
     xz -dc <arquivo>.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
     ```

---

# Modelo 1 — Amlogic S905X (`tbxserver`)

## 3. Especificações Identificadas (S905X)

| Componente | Detalhe |
|---|---|
| **SoC** | Amlogic S905X (`aarch64` / `arm64`, família `meson-gxl`) |
| **Modelo / ID (`armbian-install`)** | `109` — `T95,XiaoMI-3S,X96,BTV9` (`BOARD='s905x-t95'`) |
| **DTB (Device Tree)** | `/boot/dtb/amlogic/meson-gxl-s905x-p212.dtb` |
| **U-Boot Overload** | `u-boot-s905x-s912.bin` |
| **Sistema / Imagem Base** | Armbian `26.11.9 trixie` (Debian 13 Trixie, rebuild `ophub/amlogic-s9xxx-armbian`) |
| **Kernel** | `6.12.120-ophub` (`#1 SMP PREEMPT_DYNAMIC`) |
| **Memória Interna (eMMC)** | `/dev/mmcblk2` (`14,6 GiB`) |
| **Chip Wi-Fi** | Realtek **RTL8189ES** via SDIO (`SDIO_ID=024C:8179`, `MODALIAS=sdio:c07v024Cd8179`) |

## 4. Boot Inicial e Instalação na Memória Interna (S905X)

### Primeiro boot pelo pendrive
1. Em TV Boxes virgens com Android de fábrica, na **primeira vez** é necessário acionar o multi-boot: mantenha pressionado o botão de reset interno (geralmente dentro da entrada AV) enquanto liga o cabo de energia com o pendrive espetado.
2. Conecte o cabo de rede (`eth0`) e acesse via SSH (`ssh root@<IP_DA_TV_BOX>`, senha `1234` na imagem pronta).

### Instalação na eMMC (`/dev/mmcblk2`)
Com o sistema iniciado pelo pendrive, execute:
```bash
armbian-install
```
Informe durante as perguntas:
1. **ID do dispositivo:** `109` (`s905x` — `T95,XiaoMI-3S,X96,BTV9` / `meson-gxl-s905x-p212.dtb`)
2. **Sistema de arquivos:** `1` (`ext4`)

> Para `s905x`, o `armbian-install` desabilita automaticamente o `ampart` (`default_ampart="no"`), faz backup do bootloader padrão, cria tabela MBR na eMMC, grava `mybox-bootloader.img` e copia `BOOTFS` e `ROOTFS` ajustando `uEnv.txt`, `extlinux.conf` e `fstab`.

Ao finalizar (`[ SUCCESS ] Installation completed successfully`):
```bash
sync && poweroff
```
Remova o pendrive USB, desconecte e reconecte o cabo de energia. O sistema iniciará direto pela eMMC (`/dev/mmcblk2p1` em `/boot` e `/dev/mmcblk2p2` em `/`).

## 5. Wi-Fi no S905X (Realtek RTL8189ES — `8189es.ko`)

*(Já vem compilado e ativo na imagem pronta da Release. Siga abaixo apenas se estiver usando a imagem base do zero.)*

Na imagem base `6.12.120-ophub`, o chip `024C:8179` é detectado no SDIO (`/sys/bus/sdio/devices/mmc0:0001:1`), mas o módulo `8189es.ko` não vem incluído. Como `gcc`, `make`, `git` e os headers em `/usr/src/linux-headers-6.12.120-ophub` já estão presentes:

```bash
cd /tmp
git clone --depth 1 https://github.com/jwrdegoede/rtl8189ES_linux.git
cd rtl8189ES_linux

# Obrigatório passar ARCH=arm64 para evitar erro de arch//Makefile vazio
make -j4 ARCH=arm64 KSRC=/lib/modules/$(uname -r)/build

install -D -m 0644 8189es.ko /lib/modules/$(uname -r)/kernel/drivers/net/wireless/realtek/8189es.ko
depmod -a
echo 8189es > /etc/modules-load.d/8189es.conf
modprobe 8189es
rm -rf /tmp/rtl8189ES_linux
```

### Conectar ao Wi-Fi (`S905X`)
```bash
nmcli dev wifi rescan ifname wlan0
nmcli dev wifi list ifname wlan0
nmcli dev wifi connect "NOME_DA_REDE" password "SENHA" ifname wlan0
```
*(Ou use `nmtui`). Caso o kernel seja atualizado no futuro, recompile o `8189es.ko` para o novo `uname -r`.*

> **Nota sobre lotes:** TV Boxes S905X de lotes diferentes podem trazer outros chips Wi-Fi (`RTL8189FTV`, `SSV6051`, `RTL8723BS`, `AP6212`, etc.). A imagem pronta atende placas com `RTL8189ES` (`024C:8179`).

---

# Modelo 2 — IK316 (Allwinner H616 / H313)

## 6. Especificações Identificadas (IK316)

| Componente | Detalhe |
|---|---|
| **SoC / Plataforma** | Allwinner H616/H313 (`sun50iw9`, `aarch64`) |
| **DTB (Device Tree)** | `/boot/dtbs/allwinner/sun50i-h616-tanix-tx6s-axp313.dtb` |
| **PMIC** | `AXP313a` (`axp20x-i2c 1-0036`) |
| **Sistema / Imagem Base** | Armbian-unofficial `25.11.0-trunk` (Ubuntu `24.04 LTS Noble`) |
| **Kernel** | `6.16.1` (`#1 SMP PREEMPT`, sem `CONFIG_MODVERSIONS`) |
| **Armazenamento Interno** | **NAND (`nand0`)** no Android (`4.9.170`) — ver seção 7 abaixo |
| **Chip Wi-Fi** | iComm **SSV6006C0 / SSV6X5X** via SDIO (`SDIO_ID=3030:3030`, `MODALIAS=sdio:c07v3030d3030`) |

## 7. Armazenamento Interno e Boot (IK316: NAND vs. eMMC)

- **Por que a IK316 roda pelo microSD:**
  - Na unidade analisada (verificada via ADB no Android original com kernel `4.9.170`), o armazenamento interno é **NAND raw (`nand0`, `nand0p1`..`nand0p17`)** usando o driver proprietário de FTL da Allwinner — e **não** eMMC.
  - O kernel mainline `6.16.1` não possui driver para a NAND proprietária da Allwinner, e não há chip eMMC conectado na controladora `4022000.mmc` (`mmc2: Failed to initialize a non-removable card`).
  - Além disso, o BootROM dos SoCs Allwinner só busca o bootloader inicial na memória interna ou no **microSD (`mmc0`)**, e gravar um U-Boot de SD sobre o formato proprietário da NAND (`boot0` + FTL) pode brickar a placa.
- **Como verificar sua placa:** sem o microSD, ligue no Android e rode `ls -la /dev/block/` (via ADB ou terminal). Se aparecer `nand0`, use o boot pelo microSD; se aparecer `mmcblk...`, seu lote possui eMMC (`IK316-EMCP`).
- **Dica de performance/durabilidade:** para não desgastar o cartão microSD, é possível manter apenas `/boot` (e o U-Boot) em um microSD pequeno e mover a raiz `/` para um pendrive USB ajustando `APPEND root=UUID=...` em `/boot/extlinux/extlinux.conf` e `/etc/fstab`.

## 8. Wi-Fi no IK316 (iComm SSV6006C0 / SSV6X5X — `ssv6x5x.ko`)

*(Já vem compilado e ativo na imagem pronta da Release. Siga abaixo apenas se estiver partindo da `ik316-custom.img` original.)*

Na imagem base `6.16.1`, o chip `3030:3030` é detectado no SDIO (`mmc3:0001:1`), mas não há driver `ssv6x5x.ko` nem headers do kernel instalados.

### Passo 1 — Instalar ferramentas e preparar os headers do `6.16.1`
```bash
sudo apt-get update
sudo apt-get install -y build-essential git bc bison flex libssl-dev curl

cd /tmp
curl -L -o linux-6.16.1.tar.xz https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.16.1.tar.xz
sudo tar -xf linux-6.16.1.tar.xz -C /usr/src
rm -f linux-6.16.1.tar.xz

zcat /proc/config.gz | sudo tee /usr/src/linux-6.16.1/.config >/dev/null
cd /usr/src/linux-6.16.1
sudo make olddefconfig
sudo make -j4 modules_prepare
sudo ln -sfn /usr/src/linux-6.16.1 /lib/modules/6.16.1/build
```

### Passo 2 — Clonar, ajustar e compilar o driver `armbian_sv6256p`
```bash
cd /tmp
git clone --depth 1 https://github.com/cdhigh/armbian_sv6256p.git
cd armbian_sv6256p

# No kernel 6.16.1 mainline, ieee80211_ops.config ainda recebe (hw, u32 changed)
sed -i '3626s/6, 15, 0/6, 17, 0/' smac/dev.c

# KBUILD_MODPOST_WARN=1 é necessário por não haver Module.symvers completo
make -j4 ARCH=arm64 KBUILD_MODPOST_WARN=1 KSRC=/lib/modules/$(uname -r)/build
```

### Passo 3 — Instalar firmwares, módulo e persistência no boot
```bash
sudo cp ./ssv6x5x-wifi.cfg ./ssv6x5x-sw.bin /lib/firmware/
sudo install -D -m 0644 ./ssv6x5x.ko /lib/modules/$(uname -r)/kernel/drivers/net/wireless/ssv6256p/ssv6x5x.ko
sudo depmod -a
echo ssv6x5x | sudo tee /etc/modules-load.d/ssv6x5x.conf >/dev/null
sudo modprobe ssv6x5x
rm -rf /tmp/armbian_sv6256p
```

### Passo 4 — Verificar e conectar ao Wi-Fi (`IK316`)
```bash
sudo ip link set wlan0 up
sudo iw dev wlan0 scan | grep SSID
```
*(A imagem base da IK316 não inclui `nmcli`; utilize `wpa_supplicant` / `netplan` para conectar à rede Wi-Fi).*
